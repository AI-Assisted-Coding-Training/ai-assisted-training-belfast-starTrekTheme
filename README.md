# Planning Poker

A web application for agile estimation. Team members join a shared room, vote privately on a work item, reveal the votes together and agree on an estimate.

The MVP uses a Star Trek-inspired command-deck layout: a dark LCARS side rail, an original inline starship illustration, and a single boarding console with **Create a room** and **Join the crew** modes. Enter a display name to board; the separate playing screen displays your name alongside estimate cards and a crew manifest. Choose a Fibonacci estimate (or `?`), change it before reveal, and let the current host reveal or reset the round. Individual estimates are shown only after reveal. On smaller screens the side rail is removed and the console and playing areas stack vertically.

Open `index.html` directly in a modern browser to play. An internet connection and the documented WebSocket service are required; there is no offline/demo backend. Share the invitation link from a hosted copy of the page, or share the room code when opening local files. If disconnected, use **Rejoin room as a new session**; names can be reused, but votes and host ownership are not restored.

Select **Show join QR code** beside the room invitation link to let participants scan with their phone's camera. The QR opens the existing joining screen with the room code filled in; participants still enter their display name before joining. QR codes are generated locally, without an external service, and require a hosted HTTPS page. Local files and HTTP pages show an explanation instead of a QR; unusually long links also show an error. The room code and invitation link remain available as alternatives. Close the panel with **Close QR code** or Escape; keyboard focus returns to the opening button.

Select **Starfleet Planning Poker** in the top-left corner to leave the room and return to the front page.

A gold border marks your selected estimate on any card, moving when you choose another estimate and clearing when the round resets. Only **13** fires a rocket into the number, briefly smashing it before it reappears. Once the animation finishes, the impact star disappears and the selection border appears. These effects are visible only to the person choosing the estimate and do not delay voting. The rocket animation is skipped when reduced motion is enabled; the selection border still appears.

The host can start a **60-second timer** while voting is open. The countdown and its results appear only on that host's screen; they are not synchronized with other participants. When time runs out, crew members without an estimate are highlighted and labelled **No estimate · Time up**. Voting stays open, and each highlight clears when that person votes. The host can start another countdown after expiry. Revealing or resetting the round, disconnecting, or losing the host role clears the timer and highlights. Reloading or rejoining does not restore a timer.

Everyone sees **voting progress** while estimates remain private. After reveal, **Team alignment** shows the most common response and its share (including ties), the lowest and highest numeric estimates, and a vote-distribution bar chart. Shares use submitted votes, not the full crew, and are rounded to whole percentages. Question-mark votes appear separately and are excluded from the numeric range. Empty and question-mark-only rounds are explained without inventing numeric results. Reset returns the panel to private voting progress.

The card animations, selection borders and Team alignment panel are available to both hosts and participants joining by room code or invitation link. Other participants' incoming updates do not clear your selection; a round reset or starting a new connection does.

## Overview

- **Frontend** — this repository. A static web application, deployed to GitHub Pages.
- **Backend** — an existing service, maintained separately. The frontend talks to it over WebSocket as described in the [API contract](docs/api-contract.md).
- **Scope** — features, UI and behaviour are defined in the project backlog. Epics, stories and acceptance criteria are the source of truth for what the application does.

## Prerequisites

- Latest [VS Code](https://code.visualstudio.com/)
- GitHub Copilot licence and the GitHub Copilot Chat extension installed in VS Code
- Any modern web browser

Preflight check: Copilot Chat must reply to `Hello`.

## Getting started

1. Clone [the Star Trek repository](https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-belfast-starTrekTheme).
2. Open it in VS Code.
3. Open Copilot Chat and start working with the agent.

## Project structure

| Path | Contents |
|---|---|
| `index.html` | Self-contained room creation, joining, crew manifest, voting and host controls. |
| `.github/workflows/pages.yml` | GitHub Pages deployment workflow |
| `docs/` | Project documentation, including the [API contract](docs/api-contract.md) |
| `.agents/skills/` | Agent skills |
| `AGENTS.md` | Instructions for AI agents working in this repository |

## Deployment

Every push to `main` publishes only `index.html` to GitHub Pages for this repository. Find the deployment URL in **Settings → Pages**. No build step is needed.

Set **Settings → Pages → Source** to **GitHub Actions**. To redeploy manually, select **Actions → Deploy to GitHub Pages → Run workflow** and choose `main`. Other branches cannot deploy through this workflow.

## How we work

- Build the entire application as a single HTML file containing all HTML, CSS, and JavaScript.
- Do not use frameworks (such as React), build systems, bundlers, or preprocessors — use plain HTML, CSS, and vanilla JavaScript only.
- Work one Story per branch and pull request. Ask the agent to run the `pull-request-workflow` skill to go from branch to merged PR.
