# Agent guide: Planning Poker

**Keep this guide current.** When you make an important change to the architecture, setup, validation, deployment, backend integration, or contributor workflow, update `AGENTS.md` in the same change. Remove stale guidance and link to the authoritative details rather than copying them here.

## Scope and architecture

- Planning Poker is a shared-room estimation app: participants vote privately, then the host reveals the votes so the team can agree on an estimate.
- This repository owns the static frontend, intended for GitHub Pages. The backend is maintained separately. Use the project backlog's epics, stories, and acceptance criteria for product behavior, and the [API contract](docs/api-contract.md) for backend behavior. See the [README](README.md) for onboarding.
- Build the entire application as a single HTML file containing all HTML, CSS, and JavaScript. Use plain HTML, CSS, and vanilla JavaScript only. Do not introduce frameworks, build systems, bundlers, or preprocessors.
- The frontend entry point is [index.html](index.html), currently a coming-soon page. See [Deployment](README.md#deployment) for the GitHub Pages setup. Preview changes in a modern browser. For future room-flow changes, verify with at least two browser tabs in the same room: join, vote without exposing values, reveal and reset as host, and confirm host handoff on disconnect.

## WebSocket integration

- Follow the [API contract](docs/api-contract.md) for the endpoint, query parameters, message shapes, and errors. The frontend generates room IDs; the backend creates rooms on first connection. The first connection becomes host, and the oldest remaining participant takes over if the host leaves.
- Store your assigned ID from `welcome`. Replace local room state on each `state` snapshot; compare `hostId` with your ID to determine current host permissions. Use `hasVoted` for pre-reveal indicators; vote values are unavailable until reveal. Send vote values as strings and surface server errors.
- Reconnects are fresh sessions: expect a new ID, no previous vote, and no guarantee of retaining host status. Closing the socket is how a user leaves; the room is discarded when the last connection closes.

## Repository workflows

- Whenever the user asks to create or open a pull request (including a draft PR), use the [create-pull-request skill](.agents/skills/create-pull-request/SKILL.md) before taking any PR creation steps.
- Use the [grilling skill](.agents/skills/grilling/SKILL.md) when asked to stress-test a plan or decision. Use the [process-transcripts skill](.agents/skills/process-transcripts/SKILL.md) for transcript work; inputs, summaries, and archived originals under `transcripts/` are local and gitignored.
- [Backlog configuration](.backlog/config.json) is tracked; other `.backlog/` files are local and gitignored. The project number is a placeholder until configured; verify the target project before using the config for backlog operations.
