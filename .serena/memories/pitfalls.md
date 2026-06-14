# Workflow / Repo Pitfalls

Cross-cutting gotchas not specific to a module. (Module-specific traps: `mem:gui`, `mem:services`.)

- **Doc vs reality**: when reviewing docs, verify `README.md` against actual repo state. Past mismatch: `LICENSE` existed while docs still said "license undefined / TODO".
- **PR creation**: no PR template in this repo (`pull_request_template.md` / `.github/PULL_REQUEST_TEMPLATE` absent) — write a standard PR body.
- **PR review**: judge from diff / changed files first, then compare against the PR description — the description may not reflect later amends.
- **`downloads/`** holds temp download output; keep it gitignored so media files never enter version control.
- **Skill doc security review**: distinguish teaching examples from actual executed commands. `curl | sh`, `irm | iex`, or unparameterized SQL may appear as illustrations — flag as high-risk patterns, not automatically malicious.
- **Test baseline**: `uv run pytest` collects 19 tests and all should pass. Run it to validate CLI interface, dispatch, and service regressions.
