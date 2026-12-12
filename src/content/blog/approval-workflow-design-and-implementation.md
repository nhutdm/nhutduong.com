---
title: Approval Workflow Design and Implementation in TypeScript
excerpt: 'A minimal approval workflow in 180 lines of TypeScript: a state machine, an append-only audit log, idempotent decisions, and when to buy instead of build.'
publishDate: '2026-12-10'
tags:
  - Software Development
  - TypeScript
---

Every organization has decisions that should not rest on one person's judgment: an expense above a threshold, a production access grant, a release that ships to customers. The pattern that guards them is the approval workflow. A request enters a queue, people with the right role decide, and the outcome lands in a record an auditor can read later.

This post builds a minimal version in 180 lines of TypeScript: an explicit state machine, an append-only audit log, one idempotent decision endpoint, and a scheduled job that escalates requests nobody answered. The code passes TypeScript strict mode and a behavioral test suite. It is not sized for a large company and is not meant to be; the point is that a correct approval system is small enough to see whole.

## Why approval workflows matter

Three forces make explicit approvals worth the machinery.

Compliance needs evidence. When an auditor asks who approved a payment or a permission change, the answer has to come from a record, not memory. The workflow writes that record as a side effect: who decided, when, and what the state was before and after.

Review gates catch mistakes while they are cheap. A gate only works if the thing behind it cannot move without the decision, which is what a state machine enforces in code.

Release safety makes risk acceptance explicit. Gating a deployment means shipping requires a named person to accept the risk, not a pipeline finishing on its own.

## Four approval patterns

Most approval flows reduce to four shapes, and each makes different demands on the data model.

### Role-based approval

Any holder of a role may decide: finance approves expense reports, the on-call engineer approves access grants. No ordering, no quorum. The reference code implements this pattern end to end.

### Sequential approval

Steps run in order, each unlocking the next: manager, then finance, then a VP above some threshold. The model must remember which step the request sits on, and only that step's role may act.

### Parallel approval

Several approvers act independently, and the request completes when a condition holds: all approve, or a quorum such as two of three security reviewers. The model counts approvals instead of tracking one step.

### Hierarchical approval

Levels rise with size or sensitivity: a team lead for small amounts, a director for mid-size, a VP for the rest. This is a sequential chain where each level is a role, so the sequential pattern covers it; per-level quorums need composition the reference omits.

These are policy data, not four systems; the API contract below shows how.

## The lifecycle is a state machine

The cheapest reliable form of an approval gate is an explicit transition table: an enum of statuses, a map of legal moves, one function that enforces both.

```ts
// Concept: an explicit transition table — the single source of truth for legal status moves.
export enum ApprovalStatus {
  Draft = "DRAFT",
  PendingApproval = "PENDING_APPROVAL",
  ChangesRequested = "CHANGES_REQUESTED",
  Escalated = "ESCALATED",
  Approved = "APPROVED", // terminal
  Rejected = "REJECTED", // terminal
}

// Every legal move, in one place. A move not listed here is illegal by default.
const TRANSITIONS: Record<ApprovalStatus, ApprovalStatus[]> = {
  [ApprovalStatus.Draft]: [ApprovalStatus.PendingApproval],
  [ApprovalStatus.PendingApproval]: [
    ApprovalStatus.Approved,
    ApprovalStatus.Rejected,
    ApprovalStatus.ChangesRequested,
    ApprovalStatus.Escalated, // set only by the SLA sweeper, never by a person
  ],
  [ApprovalStatus.ChangesRequested]: [
    ApprovalStatus.Draft, // requester revises the subject...
    ApprovalStatus.PendingApproval, // ...and resubmits for review
  ],
  [ApprovalStatus.Escalated]: [
    ApprovalStatus.Approved,
    ApprovalStatus.Rejected,
    ApprovalStatus.ChangesRequested,
  ],
  [ApprovalStatus.Approved]: [], // final: an approval is not undone
  [ApprovalStatus.Rejected]: [], // final: resubmit as a new request instead
};

// Throws on illegal moves — call this before the writes.
export function validateTransition(from: ApprovalStatus, to: ApprovalStatus): void {
  if (!TRANSITIONS[from].includes(to)) {
    throw new Error(`Illegal transition: ${from} -> ${to}`);
  }
}
```

Six statuses, ten legal moves. The table is an allow-list: unlisted moves are illegal by default, so a new status cannot acquire transitions nobody reviewed. In the reference code only the SLA sweeper produces ESCALATED events; the decision endpoint has no escalation outcome. APPROVED and REJECTED have empty transition lists, so finality is enforced rather than assumed: a wrong decision is corrected by a new request, not by mutating history.

validateTransition throws on illegal moves, and applyTransition runs it inside the same transaction as the writes, so a throw rolls the whole attempt back instead of corrupting state. One limit: conditions such as "only the assigned approver may decide" do not fit a transition table; those checks live in the handler layer shown below.

## Implementation concerns

The state machine is the skeleton. Four concerns decide whether it survives real traffic: where truth lives, what the API promises, how retries stay safe, and how time is handled.

### One row for state, one log for truth

The request row answers the question readers ask constantly: what is the status of request 42? It is mutable and denormalized on purpose: one indexed row beats replaying history on every page load.

```ts
// Concept: one mutable request row plus an append-only audit log holding the real history.
export interface ApprovalRequest {
  id: string;
  subjectType: string; // what is being approved, e.g. "expense_report"
  subjectId: string; // primary key of that subject
  status: ApprovalStatus; // denormalized cache of the newest audit event's toStatus
  requestedBy: string; // user id of the requester
  approverRole: string; // which role may decide (role-based approval)
  createdAt: Date;
  updatedAt: Date;
  slaDueAt: Date | null; // when the SLA sweeper should escalate; null = no deadline
}

// Append-only: INSERT once, never UPDATE or DELETE. This log is the source of
// truth for what happened and when; `status` above just makes reads cheap.
export interface ApprovalAuditEvent {
  eventId: string;
  requestId: string;
  actor: string; // user id, or "system:sla-sweeper"
  action:
    | "SUBMITTED"
    | "APPROVED"
    | "REJECTED"
    | "CHANGES_REQUESTED"
    | "ESCALATED";
  fromStatus: ApprovalStatus;
  toStatus: ApprovalStatus;
  comment: string | null;
  occurredAt: Date;
}
```

The audit log answers the question auditors ask eventually: what happened, when, and by whom. Events are inserted once and never updated or deleted; the interface offers no path that rewrites history. In production the database should enforce that too, because application discipline alone is not a compliance control. The actor field accepts user ids and system ids alike, so human and machine decisions share one record shape. What keeps row and log consistent is not the interface but the single transactional mutation path, applyTransition, at the end of this section. The [Petasos Finance Vault](/projects/petasos-finance-vault/) project runs on the same idea: household finance as an append-only ledger that re-verifies its math after every change.

### The API surface

Four endpoints cover the lifecycle: create a request, decide on one, read one, read its audit log. The RouteTable type is documentation in code, not runtime wiring.

```ts
// Concept: the API contract — typed route table plus an approval-policy union (role-based, sequential, parallel).
export interface CreateRequestBody {
  subjectType: string;
  subjectId: string;
  policy: ApprovalPolicy;
  slaDueAt: string | null; // ISO 8601; null = no deadline
}

// Sequential and parallel are policy DATA, not new endpoints — who-may-decide is checked against policy.kind.
export type ApprovalPolicy =
  | { kind: "role"; approverRole: string } // any holder of the role may decide
  | { kind: "sequential"; approverRolesInOrder: string[] } // roles decide one after another
  | { kind: "parallel"; approverRole: string; minApprovals: number }; // quorum of role holders

export interface DecisionRequestBody {
  decision: "APPROVE" | "REJECT" | "REQUEST_CHANGES";
  comment: string | null;
  expectedStatus: ApprovalStatus; // optimistic concurrency: what the caller last saw
}

// Request verb -> audit action + target status; keeps API and audit vocabulary aligned.
const DECISION_TO_OUTCOME = {
  APPROVE: { action: "APPROVED", toStatus: ApprovalStatus.Approved },
  REJECT: { action: "REJECTED", toStatus: ApprovalStatus.Rejected },
  REQUEST_CHANGES: { action: "CHANGES_REQUESTED", toStatus: ApprovalStatus.ChangesRequested },
} as const;

// Typed route table (tRPC-style): method + path -> request and response shapes.
export type RouteTable = {
  "POST /approval-requests": { request: CreateRequestBody; response: ApprovalRequest };
  "POST /approval-requests/:id/decision": {
    request: DecisionRequestBody;
    response: ApprovalAuditEvent | { error: string };
  };
  "GET /approval-requests/:id": { response: ApprovalRequest };
  "GET /approval-requests/:id/audit-log": { response: ApprovalAuditEvent[] };
};
```

The reference implements the role-based path only; sequential needs a step pointer, parallel an approval counter. DECISION_TO_OUTCOME keeps API verbs and audit vocabulary aligned. One detail the type cannot express: the decision route also requires an Idempotency-Key header, which the next section puts to work.

### Idempotent decisions

Networks retry POSTs. A client that times out sends the same request again, and an endpoint that processes both copies has approved twice, notified twice, and written a false audit log. handleDecision carries two independent guards.

```ts
// Concept: idempotency (Idempotency-Key replay) plus optimistic concurrency (expectedStatus) in one decision handler.
export interface ApprovalStore {
  findResultByIdempotencyKey(key: string): Promise<ApprovalAuditEvent | null>;
  findPendingPastSla(now: Date): Promise<ApprovalRequest[]>; // used by the SLA sweeper below
  inTransaction<T>(work: (tx: ApprovalTx) => Promise<T>): Promise<T>;
}

export interface ApprovalTx {
  getForUpdate(requestId: string): Promise<ApprovalRequest>; // SELECT ... FOR UPDATE
  updateStatus(requestId: string, status: ApprovalStatus): Promise<void>;
  appendEvent(event: ApprovalAuditEvent): Promise<void>;
  saveIdempotencyKey(key: string, eventId: string): Promise<void>; // UNIQUE(idempotency_key)
}

export async function handleDecision(
  requestId: string, approverId: string, body: DecisionRequestBody,
  idempotencyKey: string, store: ApprovalStore,
): Promise<{ httpStatus: number; payload: ApprovalAuditEvent | { error: string } }> {
  // 1. Replay safety: a retried POST with the same key returns the stored outcome.
  const replay = await store.findResultByIdempotencyKey(idempotencyKey);
  if (replay) return { httpStatus: 200, payload: replay };
  // 2. Every check and write inside one transaction; the row lock serializes racers.
  return store.inTransaction(async (tx) => {
    const request = await tx.getForUpdate(requestId);
    if (request.status !== body.expectedStatus) { // optimistic-concurrency guard
      return { httpStatus: 409, payload: { error: `status moved on: have ${request.status}, expected ${body.expectedStatus}` } };
    }
    const { action, toStatus } = DECISION_TO_OUTCOME[body.decision];
    const event: ApprovalAuditEvent = {
      eventId: crypto.randomUUID(), requestId, actor: approverId, action,
      fromStatus: request.status, toStatus, comment: body.comment, occurredAt: new Date(),
    };
    await applyTransition(tx, event); // validate + append + notify — defined in the next section
    await tx.saveIdempotencyKey(idempotencyKey, event.eventId); // commits with the decision
    return { httpStatus: 200, payload: event };
  });
}
```

The idempotency key comes first: a retried POST carrying a seen key returns the stored outcome instead of acting again. expectedStatus is the second guard, optimistic concurrency: the caller states which status it last saw, and a moved request earns HTTP 409 with the current status. Two approvers clicking at once cannot both act on stale information.

The transaction makes both guards real: the row lock serializes concurrent decisions, the status check runs under that lock so check and write have no gap, and the idempotency key commits with the decision, backed by a UNIQUE constraint, so a crash cannot orphan it.

Two caveats stay open: row locks contend under heavy traffic on one request, though approval traffic rarely has that shape, and the reference keeps idempotency keys forever.

### Notifications and deadlines

applyTransition is the only mutation path in the system: validate, append the event, update the row, then notify. One path is what makes the earlier guarantees hold everywhere.

```ts
// Concept: side-effects and time — notify after every transition; a scheduled job escalates SLA breaches.
type TransitionListener = (event: ApprovalAuditEvent) => void | Promise<void>;
const listeners: TransitionListener[] = [];

// Register at startup, e.g. onTransition((e) => notifyApprover(e)). Kept in-process
// here; swap for a message queue when delivery must survive a crash.
export function onTransition(listener: TransitionListener): void {
  listeners.push(listener);
}

// The ONE mutation path: validate, append event, update row, then notify.
export async function applyTransition(tx: ApprovalTx, event: ApprovalAuditEvent): Promise<void> {
  validateTransition(event.fromStatus, event.toStatus); // throws on illegal moves
  await tx.appendEvent(event);
  await tx.updateStatus(event.requestId, event.toStatus);
  await Promise.all(listeners.map((notify) => notify(event))); // emit AFTER the writes, before commit
}

// Scheduled job (cron / BullMQ repeatable / Cloud Scheduler), e.g. every minute.
export async function escalateBreachedRequests(store: ApprovalStore, now: Date): Promise<number> {
  const breached = await store.findPendingPastSla(now);
  let escalated = 0;
  for (const request of breached) {
    await store.inTransaction(async (tx) => {
      const fresh = await tx.getForUpdate(request.id); // re-check under lock: races happen
      if (fresh.status !== ApprovalStatus.PendingApproval) return; // already decided — skip
      await applyTransition(tx, {
        eventId: crypto.randomUUID(), requestId: fresh.id,
        actor: "system:sla-sweeper", action: "ESCALATED",
        fromStatus: fresh.status, toStatus: ApprovalStatus.Escalated,
        comment: `SLA breached (due ${fresh.slaDueAt?.toISOString() ?? "unknown"})`,
        occurredAt: now,
      });
      escalated += 1;
    });
  }
  return escalated;
}
```

Notifications fire after the event and status writes execute but before the transaction commits, so a crash can announce a decision that never persisted. The standard fix is a transactional outbox, or a message queue in place of the in-process listener list when delivery must survive a crash.

Deadlines use a scheduled sweeper instead of one timer per request: a cron job querying requests past slaDueAt is stateless and restartable, while per-request timers are state someone must manage. The sweeper re-reads each request under a row lock and skips anything no longer pending, so it can run every minute or lose a race with an approver without double-escalating. Escalations record the actor system:sla-sweeper, which lets the audit log separate machine decisions from human ones.

## When not to build this

A 180-line reference is the right size for learning the shape, and often for a product with one or two flows. It is the wrong starting point when the approval graph is the product: dozens of flow types, rules non-engineers reconfigure weekly, delegation, out-of-office coverage, mobile push, SLA dashboards. Each is small; together they are a workflow engine, and workflow engines are a solved problem.

Buy or adopt when your organization already pays for a tool with approvals, such as [Jira Service Management](https://confluence.atlassian.com/spaces/SERVICEDESKSERVER/pages/1082527843/5.+Add+approvals+to+your+workflow) or [GitHub environment protection rules](https://docs.github.com/en/actions/reference/deployments-and-environments), or when the logic is mostly process orchestration and an engine such as Camunda or Temporal pays for itself.

Build it yourself when the approval is a small, stable gate inside your own domain logic and the audit story has to live in your database. The state machine, the append-only log, and one idempotent endpoint are a defensible core. Everything beyond that is a decision that deserves an approval of its own.
