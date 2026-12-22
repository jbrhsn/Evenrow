# Development

All source code for Evenrow lives here, one folder per app: for example `web/` (frontend), `api/` (backend), `contracts/` (smart contracts). Planning lives in [`docs/`](../docs/).

- Each app keeps its own README with setup and run commands.
- CI workflows and git hooks live at the repository root, where GitHub and the hook runner read them, and run each app's checks with that app's folder as the working directory.
- [The development plan](../docs/plan/README.md) lists the units ready to build next.
