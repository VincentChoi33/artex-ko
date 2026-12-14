# ARTEX side questions with `/btw`

English · [Chinese](README.zh.md)

You can ask a side question in a regular chat, in a task's MainAgent session, or with a Worker started directly by the current task. Each has its own side conversation, separate from the main thread. Type `/btw your question` in the main input to submit a question. Type `/btw` on its own or select **Side questions** to open the history. The panel appears as a resizable sidebar on desktop and a drawer on mobile.

Answers use a snapshot of the agent's context at the time you submit the question. You can read the answer as it streams, ask follow-up questions, stop the current answer, or clear the history. Closing the panel, refreshing the page, or losing the SSE connection leaves the model request running. **Stop** cancels only the current side question. **Clear** cancels it and deletes the side-question history while preserving the main context snapshot.

> This English edition is based on the Korean translation of the original Chinese document (`README.zh.md`). The original remains unchanged for comparison with upstream revisions.

## Implementation scope

The feature uses Go, norma v0.3.7, Next.js, and the existing Markdown, ResizablePanel, Drawer, and AlertDialog components. It requires no changes to norma and adds no dependencies. The Planner, Workers inherited from other tasks, and promotion of tool-based subtasks are outside this scope.

```mermaid
flowchart LR
    A[Main agent QueryDeps] --> B[Selected provider binding]
    B --> C[Immutable structured snapshot]
    B --> D[Main agent tool loop]
    C --> E[(Latest snapshot in PostgreSQL)]
    E --> F[Snapshot + recent successful exchanges + question]
    F --> G[Single provider request from SideQuestionService]
    G --> H[(Separate side-question history and usage)]
    H --> I[Cumulative SSE updates / side-question panel]
```

- `capture.go` marks requests as part of the main loop only in `Options.Deps.CallModel` and `CallModelSync`. The provider decorator wraps individual models downstream of the routing pool, so it records the model the pool actually selected. Compaction and summarization requests leave the snapshot intact.
- The service publishes a snapshot when a request starts, when the model finishes a response, and when the run reaches a terminal state. It excludes partial responses. norma's `MessagesForAPI` keeps tool calls paired with their results. Tool results enter the snapshot on the next main model request or when the run ends. If streaming stops early, the last valid snapshot remains available.
- A deep copy through JSON preserves structured messages, the system prompt, tool definitions, and generation parameters. Model inference holds neither a snapshot lock nor a database transaction.
- `SideQuestionService` calls one provider directly. It first summarizes earlier side questions if needed. For the final answer, it may shorten the context and retry once if the first context overflow occurs before the model emits text or a tool call. The service creates no agent session and stays separate from the tool executor, main transcript, activity stream, task graph, and task model fallback chain. Answer requests retain tool definitions for compatibility with existing structured tool context. Summary requests omit tools. Newly returned tool calls cannot execute.
- Each parent session can have one active request. Each service process can handle up to four at a time. The timeout is 120 seconds per request. Side questions have independent cancellation contexts tied to the service lifecycle.
- A side-question request stores a reference to the model configuration and a summary of non-sensitive identifying details. The service reads credentials from the existing configuration at request time. If that configuration was deleted or an identifying field such as the model, protocol, or address changed, run the main agent first to refresh the snapshot. Tests leave the product's default model unchanged.

## Persistence and recovery

`db/schema.sql` automatically creates `side_question_sessions` and `side_question_requests`. The first table stores the parent resource, latest snapshot, run ID, version, and clear version. The second stores the question, cumulative response, status, model, snapshot time, usage, event sequence number, and pagination ordinal.

The parent session key is either a conversation ID or a combination of task ID, exploration ID, and intent ID. Workers never use reusable execution slot names as keys.

The service coalesces snapshot writes by parent session and flushes them every 250 ms. The database compares `(run_id, version)` to prevent older versions from overwriting newer ones. The service saves the selected snapshot again immediately before submitting a side question. After a successful write, it releases the large in-memory snapshot. If the write fails, it keeps the unsaved version. During streaming, incoming events trigger writes of the cumulative response at most once every 250 ms. The service writes terminal states immediately and retries database errors a limited number of times.

At startup, the service marks requests left in the `running` state as `interrupted`. It preserves any partial answers and usage already in the database and skips automatic replay. The next question can use the latest successfully saved context immediately. If an older session lacks a snapshot, the user must run the main agent first. The service never reconstructs context from UI activity logs.

Clearing a session increments the clear version and deletes its requests. Conditional updates prevent delayed callbacks from restoring cleared data. Foreign keys cascade physical deletion of the parent resource. When a Worker is soft-deleted, the same transaction deletes its side-question data. The service rejects subsequent snapshots for that Worker. Before archiving a task, the service blocks new requests, waits for the main flow to stop, cancels side questions, and waits for the database writes to finish. Archive format v3 remains compatible with v1 and v2 archives that lack side-question tables.

The service stores the complete history and returns up to 20 entries per page using an ordinal cursor. Model requests include up to 20 recent successful exchanges verbatim, subject to a token budget. A separate rolling summary covers older exchanges. If the main context exceeds the budget, the service summarizes only the older part of the side question's copy and retains recent structured tool calls and results. Summarization, preparation progress, and usage accounting share the side question's concurrency limits, cancellation rules, and 120-second timeout. See [Context budgets and open-source references](CONTEXT_BUDGET.md) for details.

## HTTP API

The following paths can serve as `{parent}`. Existing authentication and resource checks apply.

- `/api/conversations/{id}`
- `/api/tasks/{id}/chat`
- `/api/tasks/{id}/intents/{iid}`

The API supports the following operations.

- `GET {parent}/side-questions?before={ordinal}` returns `items` in reverse chronological order, the active run state (`current`), snapshot metadata (`snapshot`), and the next cursor (`next_cursor`). A zero cursor requests the latest page or indicates that no more pages are available.
- `POST {parent}/side-questions` accepts JSON in the form `{ "question": "…", "client_request_id": "UUID" }`. A new request returns HTTP 202 and the request object. Repeating the same ID and question returns HTTP 200 and the existing object.
- `DELETE {parent}/side-questions` cancels the active side question and clears the history for the current parent session.
- `GET /api/side-questions/{requestID}/events` streams `snapshot` SSE events. Each event has an increasing sequence number as its `id` and the complete cumulative request object as its `data`. Clearing the history sends a `cleared` event.
- `POST /api/side-questions/{requestID}/cancel` explicitly cancels the request. The terminal state is available in the history and through SSE.

Questions can contain up to 4,000 characters. The service returns HTTP 409 if the snapshot is missing, the model configuration changed, the same parent session already has an active request, or an idempotency key conflicts. It returns HTTP 429 when all global concurrency slots are occupied. Each SSE connection starts with the cumulative state, so clients can resume without earlier text fragments. The frontend merges responses by request ID and sequence number and discards old callbacks when switching parent sessions or clearing the history.

## Validation and references

[VALIDATION.md](VALIDATION.md) records automated checks, live model usage, and known limitations.

The independent request design draws on [Grok CLI's side-question.ts at a pinned commit](https://github.com/superagent-ai/grok-cli/blob/fb97af83f06dca873281d60168430f06c8de6324/src/utils/side-question.ts). Execution isolation draws on [OpenCode at a pinned commit](https://github.com/anomalyco/opencode/tree/b3f1a96c6dd7adeb28b36dd11add1998fc84d67b). ARTEX builds context from norma's structured messages without concatenating frontend logs.
