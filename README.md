# Planning Poker

A web application for agile estimation. Team members join a shared room, vote privately on a work item, reveal the votes together and agree on an estimate.

[Visit the live site: Planning Poker (coming soon)](https://rkondratowicz.github.io/demo/)

## Overview

- **Frontend** — this repository. A static web application, deployed to GitHub Pages.
- **Backend** — an existing service, maintained separately. The frontend talks to it over WebSocket as described in the [API contract](docs/api-contract.md).
- **Scope** — features, UI and behaviour are defined in the project backlog. Epics, stories and acceptance criteria are the source of truth for what the application does.

## User journey

```mermaid
flowchart TD
    A[Open Planning Poker] --> B{Start or join?}
    B -->|Create room| C[Enter name & pick deck<br/>Become Host & share link]
    B -->|Join via link| D[Enter name & join room]
    C --> E[Vote privately on a work item]
    D --> E
    E --> F[Wait for team<br/>Voted status shown, values hidden]
    F --> G[Host reveals votes]
    G --> H[Discuss & agree on estimate]
    H --> I{Estimate another item?}
    I -->|Yes — Host resets round| E
    I -->|No| J[Leave room]
```

## Prerequisites

- Latest [VS Code](https://code.visualstudio.com/)
- GitHub Copilot licence and the GitHub Copilot Chat extension installed in VS Code
- Any modern web browser

Preflight check: Copilot Chat must reply to `Hello`.

## Getting started

1. Clone the repository.
2. Open it in VS Code.
3. Open Copilot Chat and start working with the agent.
4. Open [index.html](index.html) in a browser to preview the site locally.

## Project structure

| Path | Contents |
|---|---|
| `index.html` | Standalone coming-soon page |
| `docs/` | Project documentation, including the [API contract](docs/api-contract.md) |
| `.agents/skills/` | Agent skills |
| `AGENTS.md` | Instructions for AI agents working in this repository |

## Deployment

GitHub Pages publishes the static site from the root of `main`. No build step is required.

## How we work

- Build the entire application as a single HTML file containing all HTML, CSS, and JavaScript.
- Do not use frameworks (such as React), build systems, bundlers, or preprocessors — use plain HTML, CSS, and vanilla JavaScript only.
