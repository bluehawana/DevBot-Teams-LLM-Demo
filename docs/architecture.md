# Architecture

DevBot is one Python service with a plugin system in the middle. Teams messages and Azure DevOps service hooks come in on separate routes, both go through the plugin registry, and the code review plugin does the work with two clients: one for Azure DevOps and one for the LLM.

The code snippets on this page are illustrative sketches written for this document, not the real implementation.

## Layers

```mermaid
flowchart TB
  subgraph Adapters
    TA["Teams adapter<br/>Bot Framework ActivityHandler"]
    WH["Webhook receiver<br/>Azure DevOps · GitHub"]
  end
  subgraph Core
    REG["Plugin registry"]
    CFG["Config<br/>env > YAML > defaults"]
    ST["State store"]
    LOG["Structured logging"]
  end
  subgraph Plugins
    CR["code_review"]
    CI["cicd (skeleton)"]
  end
  subgraph Services
    ADO["Azure DevOps client"]
    LLM["LLM client<br/>ordered endpoints, failover"]
    REV["AI review service"]
  end
  TA --> REG
  WH --> REG
  REG --> CR
  REG --> CI
  CR --> REV --> LLM
  CR --> ADO
  CR --> ST
  CFG -.-> CR
  CFG -.-> LLM
```

| Route | Source |
|---|---|
| `POST /api/messages` | Teams, through the Bot Framework service |
| `POST /api/webhooks/azuredevops` | Azure DevOps service hooks |
| `POST /api/webhooks/github` | GitHub webhooks |
| `GET /health` | Load balancer and setup scripts |

## Plugins

A plugin is a class with four hooks. The registry is filled by a decorator, so adding a workflow means adding a folder and a config block, not touching the core.

```python
# Illustrative sketch
class Plugin(ABC):
    name: str

    async def on_startup(self): ...
    async def on_shutdown(self): ...
    async def handle_message(self, context, text) -> bool: ...   # True = handled
    async def handle_webhook(self, event_type, payload): ...

@registry.register
class CodeReviewPlugin(Plugin):
    name = "code_review"
    ...
```

The registry offers each message to the enabled plugins in turn until one says it handled it. Webhooks are routed by event type.

## Two sources of a review

```mermaid
sequenceDiagram
  autonumber
  participant Dev as Developer
  participant T as Teams + Bot Framework
  participant B as DevBot
  participant A as Azure DevOps
  participant L as LLM (demo: oMLX on MacBook)

  rect rgb(240,240,240)
  Note over Dev,L: Path 1 - link pasted in a chat
  Dev->>T: "can someone look at this?" + PR link
  T->>B: POST /api/messages
  B-->>T: "Reviewing PR #123..."
  B->>A: get PR, iterations, file content on both branches
  B->>L: review prompt + filtered, budgeted diff
  L-->>B: structured review
  B-->>T: review card in the chat
  B->>A: comment thread + verdict label
  end

  rect rgb(240,240,240)
  Note over Dev,L: Path 2 - service hook, no chat needed
  A->>B: POST /api/webhooks/azuredevops (PR updated)
  B->>B: last reviewed iteration known? yes
  B->>A: diff since that iteration only
  B->>L: incremental review prompt
  B->>A: comment thread + new label
  end
```

## LLM backend

| | Demo setup | Production |
|---|---|---|
| **Host** | One MacBook Pro M5 Max | Two on-prem Mac Studio servers |
| **Server** | oMLX, an MLX-based server with an OpenAI-compatible API | Ollama |
| **Model** | Qwen3.6 35B-A3B, 8-bit MLX | qwen3-coder 30B, Gemma 4 31B as fallback |
| **How the bot reaches it** | LLM calls proxied to the MacBook | Azure hybrid connection from App Service to the on-prem network |

The LLM client takes an ordered list of endpoints, each a server plus the model to use there, and tries them in order. Server addresses only ever come from the environment.

```python
# Illustrative sketch
async def chat(self, messages):
    last_error = None
    for ep in self.endpoints:              # e.g. [primary, fallback]
        try:
            return await ep.chat(messages, temperature=0.3, max_tokens=4096)
        except (TimeoutError, ConnectionError, ModelMissing) as err:
            log.warning("llm_endpoint_failed", endpoint=ep.label, error=str(err))
            last_error = err
    raise LLMUnavailable from last_error
```

At startup the bot runs a health check against each endpoint (server up, model present) with a short timeout. If none answers, the bot still starts and logs a warning, because the network path to the LLM can come up after the bot does.

The Node.js CLI variant has the same idea as an explicit switch: one setting or environment variable chooses between an OpenAI-compatible backend (oMLX) and the native Ollama API.

## Three ways it runs

```mermaid
flowchart LR
  subgraph Shared["Shared team bot"]
    AS["Azure App Service<br/>gunicorn + aiohttp worker"]
  end
  subgraph Personal["Per developer"]
    DK["Docker container<br/>web chat + health on localhost"]
  end
  subgraph Terminal["From the shell"]
    PY["Python CLI<br/>review · ask · describe · health"]
    JS["Node.js CLI<br/>review files, staged changes, GitHub PRs"]
  end
  AS --> LLM["LLM backend"]
  DK --> LLM
  PY --> LLM
  JS --> LLM
```

- **Shared bot on Azure App Service.** Registered as an Azure Bot with the Teams channel enabled and installed from a Teams app manifest. Long requests are allowed (the worker timeout is 600 s) because a 30B-class model can take a while on a large diff.
- **Docker per developer.** Corporate policy blocked the usual dev tunnel, so the bot also ships as an image. The container runs read-only, as non-root, with all Linux capabilities dropped, no new privileges, a memory and CPU cap, and small tmpfs mounts for temporary files and state. No secrets are in the image: each developer supplies their own Azure DevOps token in a local env file. Setup, update, stop and error-report scripts cover Windows and macOS.
- **CLI.** The Python CLI runs the same pipeline without Teams, which is how the review was tested against real pull requests. The Node.js CLI is a separate, lighter tool for local review and model A/B comparisons.

## Configuration

```text
Environment variables (.env)        secrets, server addresses
        overrides
YAML config (config/default.yaml)   feature flags, limits, plugin settings
        overrides
Code defaults
```

```yaml
# Illustrative shape of the plugin block
plugins:
  code_review:
    enabled: true
    kill_switch: false          # one flag turns all reviewing off
    auto_review_on_link: true
    post_review_to_pr: true
    apply_verdict_labels: true
    max_file_chars: 8000
    max_diff_chars: 30000
    extra_instructions: ""      # per-team tuning of the prompt
  cicd:
    enabled: false
```

## State

Pause lists, ignore lists and the last reviewed iteration of each pull request live in one JSON file. Writes go to a temporary file in the same folder and are renamed into place, so a crash mid-write never leaves a half-written file. In the Docker image the state folder is a small tmpfs, since the root file system is read-only.
