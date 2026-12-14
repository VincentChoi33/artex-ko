# Context budgets for long side conversations

English · [Chinese](CONTEXT_BUDGET.zh.md)

Updated 2026-09-11. The previous implementation counted each character in the JSON request as one token and inherited the main task's 32K output reservation. It could reject valid side questions prematurely when the context contained large amounts of HTML, JavaScript, or tool output.

> This English edition is based on the Korean translation of the original Chinese document (`CONTEXT_BUDGET.zh.md`). The original remains unchanged for comparison with upstream revisions.

## Comparison with open-source implementations

- [Grok CLI side-question context](https://github.com/superagent-ai/grok-cli/blob/fb97af83f06dca873281d60168430f06c8de6324/src/agent/agent.ts#L739) excerpts recent user and assistant messages. The total budget is about 2,000 characters, with a limit of 400 per excerpt. This path keeps no history across side questions.
- [Grok CLI's independent request](https://github.com/superagent-ai/grok-cli/blob/fb97af83f06dca873281d60168430f06c8de6324/src/utils/side-question.ts) uses a separate cancellation signal and caps output at 2,048 tokens when the model supports the limit. It provides no tools.
- [Grok CLI main session compaction](https://github.com/superagent-ai/grok-cli/blob/fb97af83f06dca873281d60168430f06c8de6324/src/agent/compaction.ts) estimates token counts, retains recent content, incorporates new material into the previous summary, and handles truncation across turn boundaries.
- [OpenCode session compaction](https://github.com/anomalyco/opencode/blob/b3f1a96c6dd7adeb28b36dd11add1998fc84d67b/packages/core/src/session/compaction.ts) estimates the entire request, reserves room for output and a buffer, combines recent content with a rolling summary, and sends summary requests without tools. The default budget for recent content is 8,000 tokens. Summary output is capped at 4,096 tokens.
- [OpenCode overflow recovery](https://github.com/anomalyco/opencode/blob/b3f1a96c6dd7adeb28b36dd11add1998fc84d67b/packages/core/src/session/runner/llm.ts) attempts recovery only before the assistant starts responding. The subsequent call cannot reenter the same recovery path.

ARTEX borrows the separate output budget, rolling summary alongside recent content, and bounded recovery. It keeps norma v0.3.6's structured messages and tool pairing. It omits Grok's text excerpting approach and keeps OpenCode-style main session compaction events out of the ARTEX main transcript.

## Request budget and execution

- Message estimates follow norma's method of counting UTF-8 bytes per content block and applying a 4/3 safety factor. The estimate includes the system prompt, tool schemas, and message framing overhead. The model's actual token count may differ.
- Side questions default to a maximum of 8,192 output tokens and also respect the existing output cap in the main configuration. Set the `ARTEX_BTW_MAX_OUTPUT_TOKENS` service environment variable to a value between 256 and 32,768 to configure the cap. The product's default model and main task parameters stay unchanged.
- The input budget equals the context window minus the output cap and a safety margin. If the window size is unknown, the platform default of 200K applies. The margin is 5% of the window, with a minimum of 128 tokens and a maximum of 8,192.
- The service loads successful exchanges in batches of up to 20 using increasing ordinals. It retains up to 20 verbatim exchanges, using at most a quarter of the input budget and no more than 16K tokens.
- A rolling summary covers exchanges that exceed the budget. It records their sources and context timestamps. Older assistant replies can be stale. If they conflict with new tool evidence, the latest main snapshot takes precedence.
- If the main context is still too long, the service summarizes only the older messages in its copy and retains up to 8K tokens of recent material. It keeps tool calls and results together. If one group is too large, the entire group goes into the summary.
- The service splits summary input at valid UTF-8 boundaries to fit the remaining window. Summary output is limited to 2,048 tokens. It skips caching empty summaries, truncated responses, tool calls, and over-budget summaries. Each side question allows up to 12 summary calls within the same 120-second timeout. Reaching the limit results in an explicit failure.
- On the first context overflow, the service may shorten the request and retry once if the model has emitted neither text nor tool calls. Recovery stops immediately if the estimated size fails to decrease. Other model errors and partial streams never trigger recovery.
- The same side-question request accumulates all reported usage, including summaries, failed attempts, and usage recorded before cancellation. If the provider supplies no usage data, the service records zero and leaves estimates out of actual usage.

## Persistence and UI

`side_question_sessions.memory` stores the summary of older exchanges, the last ordinal covered, and cached main context summaries keyed by snapshot identity. `side_question_requests.context_info` stores the preparation stage, the number of exchanges actually replayed, summary usage, and budget estimates.

The service saves summaries only while the original request is still running and the clear version matches. Clearing the history also clears the cache. Late writes cannot restore cleared data. A new snapshot always gets its own summary. The summary fields are included in v3 task archives. Restoring older v3 archives supplies empty objects for missing fields. Versions v1 and v2 remain compatible.

POST returns as soon as the service accepts the request. Preparation and compaction run in the background without holding an admission lock or a database transaction. SSE and the history view report the stages of preparation, exchange summarization, compaction of the copied context, and response generation. A compaction error marks the side-question request as failed. The frontend retains the error and restores the failed question as a draft, keeping the input clear of floating notifications. History polling also preserves submission errors.

## Validation record

- Automated checks passed for replaying 19, 20, 21, and 50 exchanges, retaining earlier conclusions beyond the 20-exchange window, and reusing the summary cache after restart.
- Automated checks passed for very long Chinese answers and code context, request budget allocation, tool pairing, snapshot immutability, and cache invalidation on a new snapshot.
- Automated checks covered summary failure, cancellation, truncation, excessive length, and returned tool calls. They also passed for concurrent clearing, call limits, one-time overflow recovery, and the rule against retrying partial streams.
- Tests on an isolated PostgreSQL instance passed for pagination, restarts, v1 through v3 archives, restoration of summary caches and budget metadata, older v3 archives missing the new fields, and 20 parent sessions sharing four concurrency slots.
- The Go candidate build, frontend TypeScript checks, Biome checks on modified components, and Next.js production build in an isolated directory all passed.
- The built-in browser used an isolated UI fixture at 1280 × 720 and 390 × 844. Checks confirmed the exchange summarization stage, summary coverage notice, and draft recovery after failure. There were no floating error notifications, horizontal overflow, or console errors. The temporary fixture was removed.
- Read-only replay of existing local Worker snapshots passed the new budget checks. For example, Worker #3's 293,085-character snapshot passed without a false rejection from the local character count. No external model was called.
- An automated approval review blocked a proposed live conversation test that would have sent a private Worker snapshot to Grok. The test never ran and is excluded from the passing results.
- At the user's request, the local backend restarted at 00:37 on 2026-09-11 with the existing database, data directory, and login settings. The running executable and candidate binary had matching SHA-256 hashes. Both the backend and frontend proxy returned healthy responses from `/api/health`.

The validation commands below use an isolated test database only.

```sh
go test -race ./sidequestion ./db ./server -run 'TestSide|TestCheckpoint|TestSnapshot|TestBuildRequest|TestService|TestMainSide|TestTaskArchive' -count=1
go build ./cmd/artex
npx tsc --noEmit
npm run build -- --webpack
```

The frontend production build ran in an isolated copy to protect the current preview's `.next` directory. The candidate service at `/private/tmp/artex-btw-budget-candidate` was copied to `/private/tmp/artex-btw-preview/artex` for execution. The original binary was backed up as `artex.before-context-budget` in the same directory.
