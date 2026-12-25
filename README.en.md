---
hidden: true
---

# OpenCode Developer Agents

**Language / Язык:** 🇬🇧 English · [🇷🇺 Русский](README.md)

A team of specialized agents for [OpenCode](https://opencode.ai) V2: a project manager, software architect, AI engineer, DevOps engineer, and subagents for code review, testing, security auditing, documentation, and critical review of decisions.

Agents are plain Markdown files and work with any model connected to your OpenCode — no model is hardcoded, and each agent inherits the model of the current session.

## The Team

| Agent | File | Mode | Purpose |
| --- | --- | --- | --- |
| **Project Manager** | `pm.md` | `primary` | Goal decomposition, roadmap, backlog, priorities, risks, status reports |
| **Software Architect** | `architect.md` | `all` | Architecture, ADRs, C4/Mermaid diagrams, API contracts, trade-offs, migration plans |
| **AI Guru** | `ai-guru.md` | `all` | LLMs, RAG, agents, MCP, prompt engineering, evals, guardrails, model selection |
| **DevOps / SRE** | `devops.md` | `all` | CI/CD, Docker and Kubernetes, Terraform, observability, incidents, infrastructure cost |
| **Code Reviewer** | `reviewer.md` | `subagent` | Diff review: bugs, regressions, performance, security |
| **QA / Test Engineer** | `qa.md` | `subagent` | Finding edge cases, writing and running tests, reproducing bugs |
| **Security Auditor** | `security.md` | `subagent` | Code and configuration audit: OWASP, secrets, dependencies, threat modeling |
| **Technical Writer** | `tech-writer.md` | `subagent` | READMEs, guides, changelogs, API reference, comments |
| **Critic / Devil's Advocate** | `critic.md` | `subagent` | Stress-testing ideas and plans: assumptions, risks, pre-mortem, alternatives |
| **Technical Trader** | `trader.md` | `all` | Consultations on technical analysis methods, exchange algorithms, risk management, and terminology |
| **Web Designer** | `web-designer.md` | `all` | Beautiful HTML documents and reports, presentations, landing pages, and interactive UI prototypes in HTML/CSS/JS |

### Modes

- `primary` — can be selected as the main agent of a session (via the agent switcher, usually `Tab`). Can call subagents.
- `all` — works both as a primary agent and as a subagent when called.
- `subagent` — only runs as a child agent launched from the main session or by another agent.

## Installation

Globally (for all projects) — clone the repository into the OpenCode agents directory:

```sh
git clone https://github.com/Happyphant/opencode-developer-agents.git ~/.config/opencode/agents
```

If the directory already exists and contains other agents:

```sh
cd ~/.config/opencode/agents
git init
git remote add origin https://github.com/Happyphant/opencode-developer-agents.git
git fetch origin
git checkout -b main origin/main
```

For a single project — copy or clone the repository into `.opencode/agents/` inside the project.

OpenCode picks up agent file changes on the fly; to force a reload run `opencode reload` or `/reload` in the interface.

> **Documentation does not clutter the agent list.** OpenCode treats every `.md` file in the agents directory as an agent, so `README.md`, `README.en.md`, and `AGENTS.md` include `hidden: true` in their frontmatter — they do not appear in the agent switcher or the subagent catalog. Keep this frontmatter when editing these files.

> **Model.** If an agent file has no `model` field, the current session's model is used. To pin a model, add `model: provider/model` to the frontmatter (for example, `tokenharbor/deepseek-v4.1-flash:free`) or configure `agents.<id>.model` in `opencode.jsonc`.

## Usage

### Primary Agents

Switch to the desired agent in the interface (usually `Tab`) or set the default agent in `opencode.jsonc`:

```jsonc
{
  "default_agent": "architect"
}
```

Example prompts:

- **Project Manager:** "Break the launch of the customer portal into milestones, build a backlog with acceptance criteria, and highlight the risks. Save it to `docs/roadmap.md`."
- **Software Architect:** "Design how orders are stored and synced with 1C, compare two options, and write the decision as an ADR."
- **AI Guru:** "Build RAG search over our documentation: propose the pipeline, prompts, and quality evaluation metrics."
- **DevOps:** "Set up CI to build and deploy to a VPS with rollback, and add health checks and alerts."
- **Technical Trader:** "Explain how funding rate works on perpetual futures and what risks it creates for a leveraged strategy."
- **Web Designer:** "Turn this roadmap into a beautiful HTML document with a table of contents, charts, and proper PDF printing."

### Subagents

Call subagents by name directly in the conversation with the current agent:

- "Ask **reviewer** to review my current changes."
- "Run **qa** on the payments module: find edge cases and add the missing tests."
- "Have **security** check authorization and token handling."
- "Ask **tech-writer** to update the README and add a configuration section."
- "Let **critic** evaluate this plan before we start development."
- "Ask **trader** how VWAP differs from Volume Profile and how to apply them in crypto."
- "Ask **web-designer** to turn our plan into 16:9 slide deck and an HTML report."

A subagent runs in a separate session with a clean context, and its result is returned to the parent agent.

## Subagent Delegation

Primary agents can call subagents on their own when it helps the task. The delegation scope is restricted by permissions and described in the agents' prompts:

| Agent | Can call | When |
| --- | --- | --- |
| `pm` | **any subagent** (orchestration) | Assembles the right team for the task: `architect` for tech design and estimation, `ai-guru` for LLM/RAG/agents, `devops` for infrastructure and CI/CD, `reviewer` for code review, `qa` for testing, `security` for audits, `critic` for pre-mortem and risks, `tech-writer` for documentation, `web-designer` for decks and HTML docs, `trader` for markets expertise |
| `architect` | `critic`, `web-designer` | Stress-testing a controversial architectural decision or ADR; visual layout of design docs, presentations, and prototypes |
| `devops` | `security`, `reviewer`, `web-designer` | Auditing infrastructure changes and reviewing configs, scripts, and pipelines; visual reports and prototypes |
| `ai-guru` | `tech-writer`, `pm`, `architect`, `web-designer` | Documenting results, planning work, architecting an AI feature, presentations and prototypes |
| `build`, `plan` | all subagents and `trader` | At their own discretion or on an explicit request in chat; `trader` and `web-designer` can also be selected as primary agents |
| `reviewer`, `qa`, `security`, `tech-writer`, `critic`, `trader`, `web-designer` | nobody | Subagents and consultants cannot call other subagents (recursion protection) |

A global instruction file `~/.config/opencode/instructions/web-designer.md` (wired via `instructions` in `opencode.json`) hints to every agent, including built-in `build` and `plan`, when and how to call `web-designer`.

### Orchestration via `pm`

`pm` is the root orchestrator: it may call any subagent (`subagent: * = allow`), and its prompt defines whom to call in which situation (see the table above), how to brief them, and how to integrate their results.

Loop protection:

- leaf subagents and consultants (`reviewer`, `qa`, `security`, `tech-writer`, `critic`, `trader`, `web-designer`) cannot call other agents (`subagent: * = deny`);
- chains are limited to two levels: `pm` → agent → leaf subagent (for example, `pm` → `architect` → `critic`); deeper calls are not possible;
- every agent's prompt forbids calling back the agent that launched it or handing the task back to the parent — return the result or a clarifying question instead;
- `pm` never re-runs the same subagent with the same task and never launches an agent that has already called it.

Delegation permissions are defined by `subagent` rules in the frontmatter: a general `resource: "*"` deny followed by explicit allows for the required IDs (`pm` uses `subagent: * = allow`). To change the delegation scope, update both `permissions` and the "Делегирование субагентам" section in the agent's prompt (`pm` has "Оркестрация и делегирование").

## Artifacts and Knowledge

All agents must save work results inside the project in dedicated nested directories — never in the project root or next to source code. Directories are created automatically on first write.

| What is saved | Where |
| --- | --- |
| Intermediate and final artifacts: work plans, reviews, audits, research, reports, test results, drafts, diagrams, decisions | `.opencode/artifacts/<agent-id>/YYYY-MM-DD-<short-topic>.md` (for example, `.opencode/artifacts/reviewer/2026-12-24-auth-check.md`) |
| Small non-obvious findings and notes | `.opencode/artifacts/knowledge/<topic>.md` |
| Reusable knowledge and proven procedures | project skill `.opencode/skills/<kebab-case-id>/SKILL.md` with `name` and `description` frontmatter |

Rules for working with artifacts:

- **Before starting work**, an agent checks `.opencode/artifacts/` (including other agents' subfolders) and `.opencode/skills/`, and reads relevant materials to avoid duplicate work and build on existing knowledge.
- **Intermediate results** (plans, drafts, reports, test results) are saved to `.opencode/artifacts/<agent-id>/` during the work, not only kept in chat.
- **Unexpected and non-obvious results** (hidden dependencies, API quirks, pitfalls, workarounds, discovered patterns, verified commands) are captured in project skills or `.opencode/artifacts/knowledge/` so they are not lost between sessions.
- **In the final answer**, an agent lists the paths of saved or updated artifacts and skills and the key takeaways from them.
- Secrets, tokens, passwords, and `.env` contents must never be written to artifacts or skills — sensitive data is masked.
- All agents have write access to `.opencode/artifacts/**` and `.opencode/skills/**`, including read-only agents (`reviewer`, `security`, `critic`, `trader`, `web-designer`); they still never modify source code.
- `web-designer` stores its HTML/CSS/JS results in `.opencode/artifacts/design/<topic>/` (self-contained pages that open in a browser with no build step).

## Permissions

Each agent gets only the permissions its role requires (rules are listed under `permissions` in the frontmatter):

| Agent | Code editing | Documentation editing | Shell commands | Notes |
| --- | --- | --- | --- | --- |
| `pm` | — | `.md` only | yes | Reads the project, writes plans in Markdown; orchestrator — may call any subagent |
| `architect` | — | `.md` only | yes | ADRs, design docs, diagrams; delegates to `critic` |
| `ai-guru` | yes | yes | yes | Can write prototypes and examples; delegates to `tech-writer`, `pm`, `architect` |
| `devops` | yes | yes | yes | Must ask for confirmation before destructive operations; delegates to `security`, `reviewer` |
| `reviewer` | — | artifacts and skills only | `git diff/status/log/show/blame` only | Does not modify source code; saves the review result as an artifact |
| `qa` | yes | yes | yes | Focused on tests; touches production code only when necessary |
| `security` | — | artifacts and skills only | yes (except `git push` and `rm`) | May read `.env` for auditing but masks secrets in reports; saves the audit result as an artifact |
| `tech-writer` | — | `.md` / `.mdx` only | — | Does not touch source code; saves artifacts and skills to the dedicated directories |
| `critic` | — | artifacts and skills only | yes | Analysis and recommendations only; saves the critique result as an artifact |
| `trader` | — | artifacts and skills only | yes | Trading and algorithm consultations; never modifies source code or calls subagents |
| `web-designer` | — | artifacts and skills only | yes | HTML/CSS/JS results in `.opencode/artifacts/design/`; never modifies source code or calls subagents |

Reading `.env` files by agents with write access requires confirmation (`ask`). OpenCode applies permission rules in order, with the last matching rule winning, so exceptions come after general denies. Every agent explicitly allows writes to `.opencode/artifacts/**` and `.opencode/skills/**` after its general edit restrictions.

## Repository Structure

```text
opencode-developer-agents/
├── README.md        # Russian documentation
├── README.en.md     # English documentation (this file)
├── AGENTS.md        # Rules for agents and repository contributors
├── pm.md            # Project Manager
├── architect.md     # Software Architect
├── ai-guru.md       # AI Guru
├── devops.md        # DevOps / SRE
├── reviewer.md      # Code Reviewer
├── qa.md            # QA / Test Engineer
├── security.md      # Security Auditor
├── tech-writer.md   # Technical Writer
├── critic.md        # Critic / Devil's Advocate
├── trader.md        # Technical Trader
└── web-designer.md  # Web Designer
```

## Customization

- **Change behavior** — edit the body of an agent file: it is the agent's system prompt.
- **Disable an agent** — delete the file or set `agents.<id>.hidden: true` / `disabled: true` in `opencode.jsonc`.
- **Add a new agent** — create `<id>.md` with frontmatter and prompt text, following the rules in [AGENTS.md](./AGENTS.md).
- **Restrict or extend permissions** — edit the `permissions` list in the file's frontmatter.

## Links

- OpenCode documentation: <https://opencode.ai/docs/>
- Agents in OpenCode: <https://opencode.ai/docs/agents>

---

This project is free to use — feel free to fork it and adapt it to your own workflow.
