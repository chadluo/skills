# Codex CLI

## Launch

- Agent command for `rex split`: `codex --no-daemon <flags>`. Send the first task after start (see Rex mode). Pass `--no-daemon`. Without it, Codex uses a shared background server when one already runs, and the commands then run outside the pane.
- At start, Codex can show a hook-review dialog after the folder-trust dialog. Leave it for the user.
- Flags: `-s <sandbox>`, `-c model_reasoning_effort=<level>`, `--add-dir <path>`.
- Omit `-m` to use the model in `~/.codex/config.toml`. Never pass a model name from memory, because the backend rejects retired names and the turn is lost. For an exact model, pick it from the `/model` list after start. Read the model in use from the status line.
- Effort levels differ by model; pick one from the `/model` effort list. GPT-6.2 rejects `none`; map `none` and `minimal` to `low`.
- Models: GPT-6.2 Astra for the most demanding work, GPT-6.2 Sol for everyday work at lower cost. Sol is the minimum reviewer tier, because a Terra reviewer missed a bug that Sol found. OpenAI documents no behavior difference between them; the handoff wording below applies to both.

## Roles

- Writer: `-s workspace-write`. This sandbox can block Git metadata writes (also in a worktree with `--add-dir`), the remote, the GitHub API, and some build and test tools. Tell the writer to check these with read-only commands first and to report each failure without a workaround. Run each blocked step (build, test, commit, push, PR) yourself or in a Claude Code agent.
- Reviewer: `-s workspace-write` + the no-edit rule. Do not use `read-only`; it blocks builds and tests. Use `--add-dir` for output paths outside the repo.
- `codex review` is optional: only with `--base <pinned merge-base>`, after you confirm the checkout is at the pinned head. `--commit` covers one commit only.

## Handoff wording

Add to every Codex handoff:

- `Do not end the turn while authorized work in scope remains. Do not stop after you describe what you could do or offer to do it.`
- `Add no warnings or approval steps for hypothetical risk.`
- `A person may read your messages and reply files. Put normal spaces between words and numbers.`
- `Make the reply file self-contained. Do not use shorthand or abbreviations from your reasoning or tool calls.`
- Writer: `Run the checks that fit this change: <list>. Widen only after a failure or an open concern.`
