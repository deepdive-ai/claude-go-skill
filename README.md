# claude-go-skill

A Claude Code `/go` skill that runs end-to-end verification, simplifies code, and opens a PR — all in one command.

Inspired by Boris Cherny's (Claude Code PM) personal pattern where every task ends with `/go`.

## What it does

1. **Detects your stack** and runs the right test command automatically
   - `package.json` → `npm test`
   - `requirements.txt` / `.py` files → `python -m pytest`
   - `go.mod` → `go test ./...`
   - `Cargo.toml` → `cargo test`
   - `Makefile` with `test` target → `make test`
   - Unknown → asks you for the command
2. **Runs `/simplify`** — reviews changed code for quality and efficiency
3. **Opens a PR** via `gh pr create` with a generated title and summary

If tests fail, it stops and reports before touching anything else.

## Install

Drop the `go/` folder into one of:

- `~/.claude/skills/` — available in every project
- `.claude/skills/` in a specific project — scoped to that project

Or give your agent this prompt:

> Install the claude-go-skill from https://github.com/deepdive-ai/-go into my `~/.claude/skills/go/` folder.

## Triggering

The skill fires when you say:

- `/go`
- "ship it"
- "wrap it up"
- "open a PR"
- "verify and PR"

## Requirements

- `gh` CLI installed and authenticated (`gh auth login`) for the PR step
- Tests passing before running (it won't push broken code)

## Related

- [cc-opus-4-7-quickstart](https://github.com/deepdive-ai/cc-opus-4-7-quickstart) — the guided setup skill that builds this

## License

MIT. Use it, fork it, ship it.
