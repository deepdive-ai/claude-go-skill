---
name: go
description: End-to-end verification skill. Runs tests, simplifies code, and opens a PR. Use when the user says "/go", "ship it", "wrap it up", "open a PR", or "verify and PR".
---

# /go Skill

Run this at the end of a task to verify, clean up, and ship.

## Steps

### 1. Detect stack and run tests

Check the project root for stack indicators and run the appropriate test command:

- `package.json` present → run `npm test`
- `requirements.txt` or `*.py` files present → run `python -m pytest`
- `go.mod` present → run `go test ./...`
- `Cargo.toml` present → run `cargo test`
- `Makefile` with a `test` target → run `make test`
- None of the above → ask the user what their test command is, then run it

If tests fail, stop and report the failures to the user. Do not proceed to step 2.

### 2. Run `/simplify`

Invoke the `/simplify` skill to review changed code for reuse, quality, and efficiency, then fix any issues found.

### 3. Open a PR

Run:
```
gh pr create
```

Write a clear PR title (under 70 chars) and a body with:
- Summary (1-3 bullet points of what changed)
- Test plan (what was verified)
- Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

If `gh` is not installed or the user is not authenticated, tell them to run `gh auth login` first.

## Notes

- Always run steps in order: test → simplify → PR
- If any step fails, stop and report before continuing
- If there are no uncommitted changes, skip step 3 and tell the user everything is already clean
