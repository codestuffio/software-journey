## Shared memory (Hindsight)

This repo's memory bank is `software-journey`. Other developers and other agents (Claude Code, Codex, OpenCode) read and write it too. The MCP server is `hindsight`; if your tools take a `bank_id` argument, pass `software-journey`.

- Call `recall` at three points: before starting a task, after any error you did not expect, and before declaring the task done. Phrase the query in plain words (what you are trying to do, the error text, the file or subsystem). Recall is cheap; call it more rather than less.
- Treat recalled memories as leads, not facts. They may be stale; check them against the current code before acting on them, and say when memory and code disagree.
- After solving something non-obvious, call `retain` once per solved problem (not once per step) with 1 to 3 sentences: the cause or decision, why, the file paths involved, and the commit hash if known. Good candidates: a bug's root cause, a gotcha in tooling or an API, a decision and the reason, a convention other agents must follow.
- Tag each retain with its kind (`bug`, `gotcha`, `decision`, `convention`) and the subsystem it concerns, so others can filter with `list_tags` and `list_memories`.
- Do not retain what the code or git history already says, routine progress, or anything you have not verified.
- Never retain secrets, tokens, credentials, personal data, or customer data.
- Use `recall`, not `reflect`, in routine work; `reflect` runs an extra LLM pass on the server.
- Cross-project knowledge (home-lab facts, tooling, conventions that apply to every repo) goes in the `shared` bank, not this one.
- If the `hindsight` tools are missing or fail, say so once and continue without memory. Never present something as remembered unless `recall` returned it.
- If memory has nothing useful, search past sessions: `cass search "<query>" --robot --mode lexical --days 30 --limit 5 --fields summary` (or `scripts/cass-search.sh "<query>"` from the shared-memory repo). Never run bare `cass`; it opens a TUI. Transcript hits are unverified leads too.
