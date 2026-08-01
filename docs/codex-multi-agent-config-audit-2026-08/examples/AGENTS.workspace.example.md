# Example: workspace AGENTS.md

## Workspace boundary

- `<WORKSPACE>` contains multiple independent projects, generated outputs, backups and temporary artifacts; it is not one Git worktree.
- Before Git, build, test or cleanup work, resolve the exact `<PROJECT>` and read the closest project-level `AGENTS.md`.
- Preserve unrelated projects, backups, generated artifacts and user changes.

## Shell conventions

- Windows-native shell tools and Local Coding Tools MCP use PowerShell syntax.
- FastCtx `run` and `run_background` explicitly use POSIX Bash.

## Project-specific examples

- Keep reusable renderers and profiles inside `<WORKSPACE>` when the project requires them.
- For complex Python logic, write a `.py` file under the target project and run the intended interpreter explicitly.
- Verify the actual interpreter and package environment before diagnosing import errors.
