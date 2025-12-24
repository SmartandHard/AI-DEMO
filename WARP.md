# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Repository purpose and current state

This directory is currently a lightweight workspace for AI-related projects. The only tracked file at the moment is `to do list.MD`, which contains a human TODO list of planned projects and experiments, including:

- Build out AI terminal
- Build out grocery list
- Set up email-to-agent flow
- Test email-triggered TODO execution
- Refine automation based on results

As of now, there is no source code, no package manifests (e.g., `package.json`, `pyproject.toml`), and no build or test configuration files. Future agents should treat this as an empty umbrella repo that will eventually contain one or more concrete projects.

## Commands and workflows

Because there is currently no code and no tooling configuration, there are **no repository-wide build, lint, or test commands defined yet**.

When concrete projects are added (for example, to implement "Build out AI terminal" or "Build out grocery list"):

1. Expect each project to live in its own subdirectory (e.g., `ai-terminal/`, `grocery-list/`, etc.).
2. Inside each project directory, look for:
   - A language-specific manifest (e.g., `package.json`, `pyproject.toml`, `requirements.txt`, `Cargo.toml`, `go.mod`).
   - A `README` or project-specific docs.
   - Tooling configs (e.g., `pytest.ini`, `jest.config.*`, `tsconfig.json`, linters).
3. Derive build/lint/test commands from those files and update this section with **actual, verified commands**, including how to:
   - Install dependencies.
   - Build or run the project.
   - Run the full test suite.
   - Run a single test (or a small subset of tests) using the project’s test framework.

Until such tooling exists, avoid assuming commands like `npm test` or `pytest` will work—verify them from the project’s own files.

## High-level architecture expectations

The TODO list suggests this repository will eventually host several related but distinct automation/agent projects:

- **AI terminal**: likely a CLI or TUI interface to AI models.
- **Grocery list automation**: tooling to manage grocery lists, potentially with AI assistance.
- **Email-to-agent flow**: infrastructure to receive emails, trigger agents, and execute TODO items automatically.

Future agents working in this repo should:

- Treat each concrete project as a separate module or service with its own internal architecture.
- Prefer clear boundaries between projects (separate directories and configuration) so that build and test commands don’t interfere with each other.
- Keep this `WARP.md` updated as real code and structure emerge, especially with:
  - A brief description of each project directory.
  - The key entry points (e.g., main scripts, services, or binaries).
  - Any shared libraries or utilities that multiple projects depend on.

## How to extend this file as the repo grows

When you add code or new projects, update this file to include:

- **Concrete commands** for building, running, linting, and testing each project.
- **Actual architecture notes** that summarize how modules, packages, and services relate to each other (only after they exist in code).

Do not add generic advice here; focus on facts specific to this repository’s code and tooling as it evolves.