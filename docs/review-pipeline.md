# The review pipeline

What happens between "here is a pull request" and "here is the review". The design borrows openly from public tools that do this well: the prompt patterns of PR-Agent, the path rules and file filtering of CodeRabbit, the walkthrough-plus-verdict layout of Shippie, and the stance from Google's engineering practices that a review should approve a change once it improves the code, even if it is not perfect.

The code snippets on this page are illustrative sketches written for this document, not the real implementation.

```mermaid
flowchart LR
  D["Fetch diff<br/>(full or since last iteration)"] --> F["1 Filter noise"]
  F --> P["2 Prioritise"]
  P --> I["3 Path rules"]
  I --> C["4 Budget and chunk"]
  C --> G{"Enough content?"}
  G -- no --> X["Explain and stop"]
  G -- yes --> PR["5 Prompt"]
  PR --> L["6 LLM"]
  L --> PA["7 Parse"]
  PA --> O["8 Post to Teams<br/>and the pull request"]
  O --> V["9 Verdict label"]
```

## 0. Getting a real diff

Azure DevOps reports which files changed in each iteration (push) of a pull request. The bot fetches each changed file from the source and target branches and builds a unified diff itself. Added, deleted, binary and missing files are handled as special cases.

For a re-review, only the iterations after the last reviewed one are compared, so the model sees just the new work.

## 1. Filter noise

Files that cost tokens and teach the model nothing are dropped before anything else:

- lock files (`package-lock.json`, `yarn.lock`, `poetry.lock`, ...)
- binaries and media (`.png`, `.dll`, `.pdf`, ...)
- generated code (`*.designer.cs`, `*.generated.*`)
- build output (`dist/`, `node_modules/`, `*.min.js`)

A typical pull request might touch 20 files of which 8 are worth reading.

## 2. Prioritise

If the budget runs out, the files that are skipped should be the least risky ones.

```python
# Illustrative sketch
SENSITIVE = ("auth", "login", "security", "token", "password", "crypto")
CONFIG = ("dockerfile", ".yaml", ".yml", ".tf")

def priority(f):
    path = f.path.lower()
    if any(word in path for word in SENSITIVE):
        return (0, f.size)
    if any(path.endswith(ext) or ext in path for ext in CONFIG):
        return (1, f.size)
    return (2, f.size)                      # the rest, smaller first

files.sort(key=priority)
```

## 3. Path rules

Each file gets a short extra instruction based on where it lives:

| Path looks like | Focus added to the prompt |
|---|---|
| `auth/`, `login/`, `security/` | Hard-coded secrets, token handling, injection |
| `controller/`, `api/`, `middleware/` | Input validation, error responses |
| `test_`, `.test.`, `.spec.` | Meaningful assertions, edge cases, mocking |
| `Dockerfile`, `.yaml`, `.tf` | Exposed ports, secrets, resource limits |
| `migration/`, `schema/`, `.sql` | Data safety, reversibility |

## 4. Budget and chunk

- Each file is capped at 8,000 characters; a truncated file carries a note so the model knows context is missing.
- The whole diff is capped at 30,000 characters; files that do not fit are listed by name but not sent.
- If what remains is almost empty (for example, a pull request that only touched lock files), the bot says so instead of asking the model to review nothing.

Both caps are config values, so they can be raised for a model with a larger context window.

## 5. Prompt

The system prompt does four things:

1. Explains the diff format (`+` new, `-` old, `@@` a hunk). Models read diffs better when told what they are.
2. Calibrates severity: be thorough on bugs, and certain before flagging style.
3. Allows an empty findings list and caps findings at five, so the bot does not invent problems or bury the real one.
4. Fixes the output layout: walkthrough, changed files, effort 1 to 5, security, findings, verdict.

Teams can append their own `extra_instructions` without changing the code.

## 6. LLM

One chat call at temperature 0.3 with up to 4,096 output tokens, through the client that fails over between endpoints. In the demo setup the endpoint is oMLX on a MacBook Pro M5 Max; in production it was Ollama on two on-prem Mac Studio servers.

## 7. Parse

The reply is kept in full for posting, and the walkthrough (as a summary), the effort score, the finding counts by severity and the verdict are pulled out of it.

## 8. Post

The same review goes to two places:

- **Teams**, in the chat where the link was pasted, with a verdict badge, finding counts, the effort score and which model and server answered in how many seconds;
- **the pull request**, as a comment thread, so it stays with the code.

## 9. Verdict label

```python
# Illustrative sketch
def choose_label(review):
    if review.has_critical or review.verdict == "REQUEST_CHANGES":
        return "DevBot: Needs-Senior-Review"     # also overrides a wrong APPROVE
    if review.verdict == "APPROVE" and review.findings == 0:
        return "DevBot: AI-Approved"
    if review.verdict in ("APPROVE", "COMMENT"):
        return "DevBot: Minor-Comments"
    return "DevBot: Review-Completed"            # verdict unclear: senior decides

await ado.replace_labels(pr, prefix="DevBot:", new=choose_label(review))
```

| Label | What the senior does |
|---|---|
| AI-Approved | Fast-track |
| Minor-Comments | Quick look |
| Needs-Senior-Review | Read closely, starting from the findings |
| Review-Completed | Decide; the model's verdict was unclear |

The label is advice. Nothing in DevBot blocks a merge.

## User controls

| Control | Scope | Effect |
|---|---|---|
| Kill switch | Whole bot | All reviewing off, from config |
| `!pr pause` / `!pr resume` | One conversation | No auto-review on pasted links; `!pr review` still works |
| `!pr ignore <id>` | One pull request in one conversation | Never auto-reviewed there |

These exist because auto-review is welcome until it fires on every link in a busy channel.
