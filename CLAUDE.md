# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Status

This repository is currently a **greenfield project** for a Book Management System. As of this writing, it contains only a `README.md` with the project title — no source code, build configuration, dependencies, or tests have been added yet.

When the user asks to add features, the first task is typically to choose and scaffold a stack (language, framework, package manager, test runner). Confirm the intended stack with the user before scaffolding rather than assuming one.

## When This File Is Out Of Date

Once the project is scaffolded, this file should be updated to include:

- **Build / run / test commands** — including how to run a single test
- **Architecture** — the big-picture structure that requires reading multiple files to understand (data model for books, persistence layer, API surface, UI layout, auth model, etc.)
- **Conventions** — anything non-obvious that a new contributor would otherwise have to learn by trial and error

If you find yourself working in this repo and the sections above are still placeholders, update them as part of your change.

## Git Workflow

- Default branch: `main`
- Feature branches in this environment use the pattern `claude/<description>-<suffix>` (see the currently checked-out branch for an example)
- Push with `git push -u origin <branch-name>`; do not push to `main` directly
