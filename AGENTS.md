# Agent instructions

<!-- spec-plan:layout -->
## Repository layout

| Folder | Holds |
|---|---|
| `docs/` | Planning and documentation only: PRD, UI/UX, mockups, SPEC, development plan |
| `development/` | All source code, tests, and app config, one folder per app (`web/`, `api/`, `contracts/`) |
| `learnings/` | Optional: the learning track for this project, made with the `create-learning-repo` skill |
| `content-creation/` | Optional: posts and articles about the project, one folder per post, plus `voice.md` |

- New source files go under `development/<app>/`, never at the root or in `docs/`. Planning and notes never go in `development/`.
- The root keeps only repo-wide files: `README.md`, `AGENTS.md`, `.github/` workflows, git hook config, `.gitignore`, licence.
- Run app commands from the root with a folder flag (`pnpm --dir development/web test`, `uv run --directory development/api pytest`), or as `docs/SPEC.md` §13 lists them.

<!-- spec-plan -->
## Project plan (spec-driven)

- Start with `docs/plan/README.md`: unit status, the dependency graph and the units ready to start.
- Requirements: `docs/PRD.md`. Screens, flows and visual style: `docs/uiux.md`, with mockups in `docs/wireframes.html` (when the product has a UI). Design, commands and engineering rules: `docs/SPEC.md` (§13).
- Work one unit at a time, following "How to work this plan" in the plan README. Commit as `U##: <title>`.
- Requirement changes go PRD → UI/UX → SPEC → plan before any code.

## Working with the owner

- This is a learning project. The owner writes all code under `development/` by hand. Explain, ask questions, review and point to docs; do not write or edit code there unless the owner asks for it in the current message.
- The owner is comfortable with SQL and new to Rust, TypeScript and React.
- Finishing a unit includes an entry in `learnings/build-log.md`, written by the owner.
- Articles and posts use only facts from the build log. See `content-creation/README.md`.
- Use only invented data in code, docs, issues and posts.
