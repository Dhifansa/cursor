# AGENTS.md

Guidance for AI agents working in this repository.

## Repository status

This repository currently contains only a placeholder `README.md` (`# cursor`). There is no application source, package manifests, Docker configuration, or automated test/lint setup yet.

## Standard commands

None defined in-repo until a stack is added (for example `package.json`, `pyproject.toml`, or `Makefile`).

## Cursor Cloud specific instructions

- **Update script**: No dependency refresh is required; the VM update script is a no-op (`true`) until manifests exist.
- **Services**: None to start. Do not add `docker compose up`, dev servers, or migrations to the update script.
- **VM tooling available**: Node.js (v22 via nvm), `npm`, `pnpm`, Python 3.12, and Git are installed on the Cloud Agent VM.
- **When code is added**: Replace the update script with the appropriate install command for the chosen package manager (for example `npm install`, `pnpm install`, `uv sync`). Document lint, test, and dev-server commands in this file and point the update script only at dependency installation—not service startup.
- **Git**: Remote is `origin` on `main`; the tree matches `origin/main` with a single tracked file (`README.md`).
