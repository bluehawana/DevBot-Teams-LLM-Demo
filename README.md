# DevBot: AI code review in Microsoft Teams, on local LLMs

**A Teams bot that does the first pass of every pull request review.** Paste an Azure DevOps pull request link in a Teams chat, and DevBot fetches the diff, reviews it with a locally hosted LLM, and posts the review in the chat and on the pull request. A label on the pull request tells the senior reviewer whether to fast-track it or read it closely.

No cloud AI service is involved. In production the models ran on two on-prem Mac Studio servers, so the code never left the company network. The demo setup described here runs the same bot against a MacBook Pro M5 Max serving the model with oMLX.

**In a hurry?** [Architecture](#architecture) · [How it's built](#how-its-built) · [Problems solved](#problems-solved-along-the-way) · [About the source code](#about-the-source-code)

> This is the demo repository: a description of how the system works, with diagrams. The source code is private and **can be reviewed on request**; see [About the source code](#about-the-source-code). This project belongs to Harvad Li; see [Ownership and use](#ownership-and-use).

| | |
|---|---|
| **What it is** | A Microsoft Teams bot plus a command-line tool, built for a development team in an enterprise IT department, that automates developer workflows. Code review is the first workflow; CI/CD notifications are next. |
| **Stack** | Python · aiohttp · Bot Framework SDK · Azure DevOps REST API · oMLX (MLX, OpenAI-compatible) · httpx · pydantic-settings · structlog · Docker · Azure App Service · Node.js (CLI variant) |
| **Runs on** | Demo: one MacBook Pro M5 Max running oMLX, with the bot's LLM calls proxied to it. Production: Ollama on two on-prem Mac Studio servers, primary and fallback. |
| **LLMs** | Demo: Qwen3.6 35B-A3B (8-bit MLX) with a 64K context window. Production: qwen3-coder 30B, with Gemma 4 31B as fallback. All inference is local. |
| **Result** | Senior review time on a pull request went from about 6 hours to about 60 minutes, because the senior reads from the bot's findings instead of from scratch. |
| **Principle** | Advisory only. The bot comments and labels; it never blocks a merge. |

## The problem

Code review was the bottleneck. Pull requests sat for hours, sometimes days, before anyone looked at them. When reviews did happen they were uneven: one reviewer caught everything, another approved on sight. The team and the codebase were both growing.

At the same time, two on-prem Mac Studio servers were running Ollama with dozens of models, used only for ad-hoc experiments.

The idea: let the bot do the first pass of every review, so it catches the obvious bugs, security slips and missing error handling, and the humans spend their time on design and architecture.

## What it does

| You do | DevBot does |
|---|---|
| Paste a pull request link anywhere in a Teams chat | Acknowledges, fetches the diff, reviews it, posts the review in the chat and as a comment thread on the pull request, and sets a verdict label |
| Paste the same link again after pushing a fix | Reviews only what changed since the last review |
| Open a pull request (no Teams needed) | An Azure DevOps service hook triggers the same review automatically; a new push triggers an incremental one |
| `!pr ask <link> "Is this backwards compatible?"` | Answers the question from the diff, with file references |
| `!pr describe <link>` | Writes a pull request description: summary, changes by area, testing notes |
| `!pr list`, `!pr status`, `!pr stale` | Lists open pull requests, shows one, shows the ones waiting too long |
| `!pr pause`, `!pr resume`, `!pr ignore <id>` | Stops and starts auto-review in a busy chat, or skips one pull request |

Every review has the same shape, so a senior reviewer knows where to look:

```text
AI Code Review - PR #123: Fix login retry
[Needs-Senior-Review]  Findings require senior attention - read from here, not from scratch.
5 files reviewed, 2 skipped | Effort: 3/5 | Findings: 1 critical, 1 warning, 0 suggestions

Walkthrough      2-3 sentences on what the change does
Changed files    one line per file
Security         findings, or "none identified"
Findings         at most 5, each with severity and file
Verdict          APPROVE / COMMENT / REQUEST CHANGES

Reviewed by qwen3-coder:30b on primary in 12.3 s | Not accurate? Reply with feedback
```

(Illustrative example, not a real pull request.)

## Architecture

```mermaid
flowchart LR
  subgraph Teams["Microsoft Teams"]
    U["Developer pastes<br/>PR link or !pr command"]
  end
  BF["Bot Framework<br/>service (cloud)"]
  subgraph Bot["DevBot · Python aiohttp"]
    A["/api/messages<br/>Teams adapter"]
    W["/api/webhooks/azuredevops"]
    R["Plugin registry"]
    CR["Code review plugin"]
    CI["CI/CD plugin<br/>(skeleton)"]
    AI["AI review service<br/>filter · prioritise · chunk · prompt · parse"]
    S[("State store<br/>JSON file")]
  end
  ADO["Azure DevOps<br/>REST API"]
  subgraph Local["Demo LLM host · MacBook Pro M5 Max"]
    M1["oMLX<br/>OpenAI-compatible API<br/>Qwen3.6 35B-A3B, 8-bit MLX"]
  end
  M2["Production only:<br/>two on-prem Mac Studios<br/>Ollama, primary + fallback"]
  U --> BF --> A --> R
  ADO -- "service hook:<br/>PR created / updated" --> W --> R
  R --> CR
  R --> CI
  CR --> AI
  CR --- S
  CR <--> ADO
  AI -- "proxied LLM calls" --> M1
  AI -. "production" .-> M2
  CR -- "review + label" --> ADO
  CR -- "review" --> A --> BF --> U
```

Teams never talks to the bot directly: messages go through Microsoft's Bot Framework service, which posts them to the bot's HTTPS endpoint. The bot must therefore be reachable from the cloud while also reaching an LLM that only exists on a private machine or network. See [docs/architecture.md](docs/architecture.md) for how that was solved and for the three ways DevBot is run.

### Tech summary

| Layer | What is used |
|---|---|
| **Chat front end** | Microsoft Teams through the Bot Framework SDK for Python; a Teams app manifest with the command list; welcome message and `help` handled by the adapter |
| **Bot server** | Python 3.11, aiohttp, one route each for Teams messages, Azure DevOps service hooks, GitHub webhooks and a health check; gunicorn with the aiohttp worker in production |
| **Plugins** | Abstract base class with startup, shutdown, message and webhook hooks; decorator-based registry; each plugin reads its own block of the YAML config |
| **Source control** | Azure DevOps REST API over async httpx: pull requests, iterations, file content, comment threads, labels |
| **LLM** | Demo: oMLX on a MacBook Pro M5 Max, OpenAI-compatible `/v1/chat/completions`, context window raised from 32K to 64K tokens. Production: Ollama `/api/chat` on two Mac Studios, primary and fallback, each with its own model. Temperature 0.3, 4096 output tokens, 300 s timeout for 30B-class models |
| **Config and state** | pydantic-settings for secrets from the environment, YAML for feature flags; environment overrides YAML overrides code defaults; a small JSON state file written atomically |
| **Delivery** | Azure App Service for the shared bot; a hardened Docker container per developer (read-only, non-root, all capabilities dropped) with a small web chat page; one-click setup and update scripts for Windows and macOS |
| **CLI variant** | Node.js command-line tool for local review of files, staged changes and GitHub pull requests, switching between oMLX on the MacBook and Ollama on the production servers with one setting |

## How it's built

| Part | What it does |
|---|---|
| **Teams adapter** | Receives each activity from the Bot Framework, hands the text to the plugin registry, and answers `help` itself. |
| **Webhook receiver** | Parses Azure DevOps service hooks (pull request created, updated, merged) and routes them to the plugin that cares about that event type. |
| **Code review plugin** | Detects pull request links with a regex that accepts both URL styles Azure DevOps uses, runs the commands, and applies the user controls (kill switch, pause per conversation, ignore per pull request). |
| **AI review service** | The review pipeline: filter noise files, put security-sensitive files first, add review instructions by file path, fit the diff into a character budget, prompt, and parse the reply. See [docs/review-pipeline.md](docs/review-pipeline.md). |
| **LLM client** | A list of (server, model) pairs tried in order. If the primary server is down, slow or missing the model, the request goes to the fallback with no manual step. A health check confirms each server is up and has its model loaded. Server addresses come from the environment only; in the demo the list points at the oMLX proxy on the MacBook. |
| **Azure DevOps client** | Fetches file content from the source and target branches and builds a real unified diff, posts the review as a comment thread, and swaps verdict labels. |
| **Incremental reviews** | Remembers the last reviewed iteration of each pull request. A re-review only sends the newer iterations to the LLM, or says "no new changes". |
| **Verdict labels** | One of four labels on the pull request, so seniors can triage from the pull request list. Old bot labels are removed first, so they never stack. |
| **State store** | Pause lists, ignore lists and reviewed iterations survive a restart: a JSON file written to a temporary file and renamed into place. |
| **CLI** | Runs the same review pipeline from a terminal (`review`, `ask`, `describe`, `health`) without Teams, for testing and for developers who prefer the shell. |
| **Tests** | pytest for the URL regex, file filtering, path rules, prioritisation, effort and summary parsing, user controls and the state store; manual end-to-end scripts against a real pull request and a real model. |

### Problems solved along the way

- **The LLM was reviewing file names, not code.** The first diff call returned only change metadata (`[edit] /path/file`). The fix was to fetch the file from both branches and compute the unified diff in the bot, handling added, deleted, binary and missing files.
- **Noise in, noise out.** Lock files, binaries, generated code and build output wasted most of the context and confused the model. Filtering them out did more for review quality than changing the model.
- **Running out of context on big pull requests.** Each file has a cap and the whole diff has a budget. Security-sensitive files go in first, so if the budget runs out it is the low-risk files that get skipped, and the model is told what was left out.
- **A bot that cries wolf gets muted.** The prompt explains the diff format, asks for thoroughness on bugs and caution on style, allows an empty findings list, and caps findings at five. Users can pause it per chat.
- **The model says APPROVE but lists a critical finding.** A safety net overrides the label to Needs-Senior-Review whenever a critical finding is present.
- **Cloud in, on-prem out.** Teams can only reach a public HTTPS endpoint, and the LLMs are only on a private network. In production the shared bot runs on Azure App Service and reaches the Mac Studios through an Azure hybrid connection; the bot starts even if the LLMs are not reachable yet and picks them up when they come online.
- **Getting it onto developers' machines.** Corporate policy blocked the usual dev tunnel tool, so the bot also ships as a Docker image with setup, update, stop and error-report scripts. A developer adds their own Azure DevOps token and is running in a few minutes.
- **Big diffs against a small context.** oMLX started with a 32K-token context window, which cut off whole-repository analysis in the CLI. Raising it to 64K tokens let reviews of files up to about 20 KB go through in one call.
- **A secrets scare.** Early on, credentials from other projects were pasted into the bot's local env file by mistake. Nothing was committed, but it led to a written credential policy: only bot secrets in the file, minimum-scope tokens, rotation steps for each secret.

## Related public work

The review pipeline grew out of an earlier, public experiment: [Codereviewer-LLM-AzureDevOps-Grafana](https://github.com/bluehawana/Codereviewer-LLM-AzureDevOps-Grafana), a webhook-driven Azure DevOps reviewer with Teams notifications and Grafana dashboards. DevBot moved the review into Teams as a two-way bot, switched to locally hosted models, and added incremental reviews, verdict labels and user controls.

## Status

- [x] Plugin architecture, Teams adapter, webhook receiver
- [x] AI review on link paste, posted to Teams and to the pull request
- [x] Automatic review on pull request created and updated, through service hooks
- [x] Primary and fallback LLM servers with automatic failover
- [x] Demo setup on a MacBook Pro M5 Max with oMLX
- [x] File filtering, path-based review focus, prioritisation, chunking
- [x] Incremental reviews, verdict labels, `ask`, `describe`, pause, resume, ignore, kill switch
- [x] State that survives restarts
- [x] Azure App Service deployment and a per-developer Docker distribution
- [x] CLI for the review pipeline, and a Node.js CLI variant with switchable LLM backends
- [ ] Scheduled stale pull request reminders in team channels
- [ ] Automatic reviewer assignment
- [ ] CI/CD plugin: build failure and deployment notifications (skeleton only)
- [ ] Test result summaries
- [ ] Config reload without restart; rate limiting on LLM calls

## About the source code

**The code can be reviewed on request.** It lives in a private repository and is not published here: it was built for an employer's internal developer platform, and publishing the implementation could raise intellectual-property and security questions. This repository holds only the description and diagrams, written for this purpose; the code snippets in `docs/` are illustrative sketches, not the real implementation.

If you are evaluating this work, for example in an interview process, ask, and I will walk you through the real code, the design decisions and a live review.

## Ownership and use

**© 2026 Harvad Li.** The text and diagrams in this repository are the owner's; the implementation is private and not licensed.

To ask for permission to use any of it, or to request a code review, contact the owner through [GitHub](https://github.com/bluehawana) or [bluehawana.com](https://bluehawana.com/pages/contact.html).
