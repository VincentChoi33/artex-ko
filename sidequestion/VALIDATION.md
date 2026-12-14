# `/btw` validation summary

English · [Korean](VALIDATION.ko.md) · [Chinese](VALIDATION.zh.md)

This summary covers the side-question interface and automated checks recorded on 2026-09-10 for branch `codex/btw-side-question`, based on commit `8dae851b9b622f2ff2631f332fde9719d0b16fba`. The original Korean record is preserved in [VALIDATION.ko.md](VALIDATION.ko.md).

## Engineering checks

The side-question tests and race checks passed in an isolated environment using Go 1.26.3, norma v0.3.6, Next.js 16.2.9, and a separate PostgreSQL database and data directory.

- Snapshots preserved structured messages and tool pairs, excluded partial answers, and recorded the selected model.
- Main and side conversations ran concurrently. Cancelling either left the other running. Side questions executed no tools and kept the main transcript and activity separate.
- Tests covered pagination, duplicate submissions, interrupted responses, restarts, clearing history, parent deletion, and archive versions v1 through v3.
- The service enforced one active request per parent session and four per process. Usage remained associated with the side question on cancellation or failure.
- TypeScript, Biome checks on the three new modules, and the Next.js production build passed. The build reported an existing warning about workspace root detection with multiple lockfiles.

## Browser checks

Desktop and 390 × 844 mobile checks covered the sidebar, drawer, follow-up questions, stopping an answer, clearing history, and switching between the MainAgent and two Workers.

Closing and reopening the panel restored the completed response. After a page refresh, entering `/btw` alone recovered the history. Clearing the history required confirmation and preserved the main transcript and snapshot. The narrow layout had no horizontal overflow. Browser logs showed no errors or warnings.

Two early Worker checks failed to establish an overlapping execution window and were excluded from the results. A controlled local fixture verified concurrency on a subsequent run.

## Limits of the results

The full Go regression suite still had two existing temporary-directory cleanup failures in the `server` package. Both reproduced on the unchanged baseline.

- `TestInheritedActivityDetailAndRelationDeletion`
- `TestTaskMetadataPatchReturnsRenameAndPin`

A separate `TestCoreTaskLifecyclePG` assertion failed only on the baseline. The final run passed that assertion. No existing assertions were changed to hide failures.

The streaming provider returned no usage data. A recorded zero in those cases indicates missing usage information and does not establish whether charges applied. Non-streaming usage and usage in the failure and cancellation fixtures were saved correctly.
