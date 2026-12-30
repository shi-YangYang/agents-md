# agents-md

English · [简体中文](README.zh-CN.md)

A set of instructions for coding agents working on new or existing software projects, with one main file and six companion guides.

## Use in your project

Copy the seven files from [project/](project/) to the paths below in your project. Merge existing instructions rather than overwriting them. Every agent must read `AGENTS.md` and all six guides in full at startup, regardless of the task.

| Source | Destination | What it covers |
| --- | --- | --- |
| [project/AGENTS.md](project/AGENTS.md) | `AGENTS.md` | Required reading, agent roles, development rules, verification, and delivery |
| [project/project-setup.md](project/project-setup.md) | `.ai/rules/project-setup.md` | New project setup and onboarding existing projects |
| [project/spec-workflow.md](project/spec-workflow.md) | `.ai/rules/spec-workflow.md` | Specifications, decisions, handoffs, acceptance, and rework |
| [project/git-workflow.md](project/git-workflow.md) | `.ai/rules/git-workflow.md` | Git permissions, branches, commits, pushes, pull requests, and synchronization |
| [project/readme-writing.md](project/readme-writing.md) | `.ai/rules/readme-writing.md` | Writing READMEs and maintaining project documentation |
| [project/frontend-design.md](project/frontend-design.md) | `.ai/rules/frontend-design.md` | Interface copy and layout, UI component reuse, and consistent interactions |
| [project/backend-design.md](project/backend-design.md) | `.ai/rules/backend-design.md` | Domain models, module boundaries, API contracts, service responsibilities, and database design |

You can start with a request like this.

> Read AGENTS.md and review the existing settings page. I want users to be able to restore the default settings. Draft the acceptance criteria so we can agree on what happens to unsaved changes before you implement it.

[MIT License](LICENSE)
