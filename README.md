# agents-md

English · [简体中文](README.zh-CN.md)

Reusable instructions for working with coding agents on new or existing software projects. They cover how to agree on a change, implement it, and check it against the agreed requirements. Companion guides cover frontend UI design and components as well as backend system architecture and design.

## Use in your project

Copy the files to the following paths, relative to your project root. If a file already exists, merge the relevant rules with the project's own instructions.

| Source | Destination | What it covers |
| --- | --- | --- |
| [AGENTS.md](AGENTS.md) | `AGENTS.md` | Project setup, specifications, agent roles, verification, and Git workflow |
| [frontend-design.md](frontend-design.md) | `.ai/rules/frontend-design.md` | Interface copy and layout, UI component reuse, and consistent interactions |
| [backend-design.md](backend-design.md) | `.ai/rules/backend-design.md` | Domain models, module boundaries, API contracts, service responsibilities, and database design |

You can start with a request like this.

> Read AGENTS.md and review the existing settings page. I want users to be able to restore the default settings. Draft the acceptance criteria so we can agree on what happens to unsaved changes before you implement it.

[MIT License](LICENSE)
