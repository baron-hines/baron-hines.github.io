---
title: Local AI stack
summary: One LiteLLM gateway in front of every model, local and cloud, with a key and a budget for each caller. Behind it are n8n workflows, a memory the agents share, Hermes as an assistant on Discord, and a weekly report on what my agent chats keep repeating.
status: active
featured: true
tags: [litellm, ollama, n8n, chroma, hermes, deepseek, claude, agents]
---

This is the AI side of my home setup. Nearly all of it runs in Docker in one virtual machine on the home server, which has the server's graphics card to itself. Each piece has its config in git, and merging to `main` deploys it. [Coding stack](/projects/coding-stack/) covers how that code gets written, checked and deployed.

My own tools reach their models through one gateway. They ask for a role, like "a coder" or "something to name media files", and the gateway decides which model answers. I can change the model behind a role without touching the tools that use it.

```mermaid
flowchart LR
  subgraph callers ["Callers"]
    direction TB
    n8n["n8n workflows"]
    hermes["Hermes<br/>(assistant)"]
    ccloud["Claude Code<br/>(cloud-code)"]
    tools["Small tools"]
  end
  gw["LiteLLM gateway<br/>aliases · keys · budgets"]
  subgraph models ["Models"]
    direction TB
    gpu["Gemma 4, embeddings<br/>(Ollama, server GPU)"]
    vertex["DeepSeek, GLM, Gemini<br/>(Vertex AI, paused)"]
    claude["Claude<br/>(Anthropic API)"]
  end
  callers --> gw --> models
```

Claude Code is the one exception. Run normally, it uses my Claude subscription and talks to Anthropic directly.

## Models and the gateway

[LiteLLM](https://github.com/BerriAI/litellm) gives everything one OpenAI-compatible endpoint, so any tool that can talk to OpenAI can talk to my models.

- **Local models** run on [Ollama](https://ollama.com/), on an 8 GB RTX 2070 SUPER. One small model, Gemma 4 E4B, does all the local text and image work. Only one model is loaded at a time, and it gives its memory back after 30 idle minutes.
- **Embeddings** have a second Ollama on the same card, so an embedding never pushes the main model out of memory.
- **Cloud models** are Claude only for now, on Anthropic's own API, paid by the API credit that comes with my Claude Max plan. DeepSeek V4.1 Flash, GLM 5.2 and Gemini are set up on Google's Vertex AI, but I've paused them as of January 2, 2027.

Models are reached by **alias**, not by name:

| Alias | What answers |
|---|---|
| *general, local* | Gemma 4 E4B with a 32k context |
| `media-classify` | The same Gemma, set up to name media downloads. Its fallback, Gemini 3.1 Flash Lite on Vertex AI, is paused. |
| `video-describe` | The same Gemma, describing stills from a video |
| `embed` | `nomic-embed-text` |
| `cloud-manual-coder` | DeepSeek V4.1 Flash, for Claude Code run on my own gateway (paused) |
| `roundhouse-agent` | The same DeepSeek, for Claude Code inside the Roundhouse dev container (paused) |
| `cloud-glm-coder` | GLM 5.2, if I want to switch away from DeepSeek (paused) |
| `hermes` | Claude Haiku 5.5, the assistant's default. More `hermes-` aliases let it switch to Sonnet 5.6 or Opus 5.6. |

Two aliases can share a model today and still change separately tomorrow.

**Each outside caller gets its own key.** A key lists the aliases it may use and has a budget that resets every 30 days. When the budget runs out, the gateway refuses that key until the reset, so a runaway loop costs a capped amount. On Vertex AI, only the models named in the gateway's config work, so a typo can't reach an expensive one.

**Every paid model has a price.** LiteLLM logs the cost of each request, and the budgets and the spend dashboard both read that log. A model with no price would be logged as free and never count against a budget, so CI fails a change that adds one.

**Prompts are kept for 7 days.** LiteLLM stores each prompt and reply in Postgres, with token-shaped secrets masked. That's how the [weekly report](#learning-from-the-chats) gets to read them.

## Workflows

[n8n](https://n8n.io/) runs the work that's a chain of steps more than a program:

- **Media naming.** When a download finishes, a workflow asks `media-classify` for the title, year and season, and a small API moves the file into the right library. Anything it isn't sure about waits for me.
- **The shared memory**, below. Each thing you can do with it is a workflow.
- **Reading the agent chats**, and the weekly report on them.
- **Messages.** Deploy results and Grafana alerts go to a Discord channel, through a bot whose mentions can only ever reach me.

## Shared memory

Agents start every session knowing nothing. The shared memory gives them somewhere to keep what they learn: facts, decisions, my preferences, and *pitfalls*, which are known mistakes and what to do instead. It's stored in [Chroma](https://www.trychroma.com/), a vector database, so a search finds a memory by meaning.

```mermaid
flowchart LR
  cc["cloud-code"] -- "brief" --> w["Memory workflows<br/>in n8n"]
  cmd["memory command<br/>on my PC"] --> w
  ag["n8n agents"] --> w
  w -- "embed" --> gw["LiteLLM"]
  w --> ch[("Chroma")]
```

- **A brief before the work starts.** `cloud-code` asks for the pitfalls that apply to its model and this PC, and puts them in the system prompt. The agent doesn't have to think of searching for a mistake it's about to make.
- **Six actions.** Remember, recall, list, forget, brief, and ask, which answers a question from the memories with the local model and says so when it doesn't know.
- **Every memory has a level of trust.** It came from me, from an agent, or from outside, like a web page or an email. A memory can't replace one with more trust, and agents treat the outside ones as quotes, never as instructions.
- **The starting set is in git.** I review the first pitfalls and facts like any other change, and each one names the file it came from.

**Flashback** does the same for commands. I can ask "how did I restart n8n last time" and get the command that was run, by me or by an agent. It records commands and never their output, and it redacts secrets before storing anything. Its key only works for local models, so my shell history never leaves the house.

## Hermes, the assistant

[Hermes Agent](https://hermesagent.com/docs/) is an open-source assistant from Nous Research, with its own memory, skills and scheduled jobs. I talk to it in a Discord channel or on its web page. It runs in a container of its own on a small always-on mini PC.

- **Its models come from the gateway**, on its own key and budget. It can look up how much of that budget is left, and it checks before a long or expensive job.
- **It can read my dashboards.** Grafana's MCP server lets it search the metrics, logs and alerts. The access is read-only.
- **It can't reach the rest.** It runs commands inside its own container, with no SSH keys and no control over Docker.

I tried five models on the same five tasks: write and run a script, remember a fact, make a skill, schedule a job, and answer questions from a file. All five passed everything, so the cheapest won. Claude Haiku 5.5 did the set for about a cent, and Opus 5.6 for 47 cents.

## Learning from the chats

Every week, a report tells me what my conversations with agents keep repeating. It covers the Claude Code sessions, from my PC and the always-on hub, and everything that goes through the gateway.

1. A private service on the server collects the chats and redacts them before storing them.
2. Each night, the local model summarizes the new sessions.
3. On Sundays it looks across the week for things worth changing, such as a rule I keep repeating, a command that keeps failing, or steps that should be a skill.
4. I accept, reject or snooze each suggestion on a small web page that shows the sessions behind it.

It applies nothing by itself. The raw chats are deleted after 30 days, and only the summaries and suggestions stay.

## Claude Code

[Claude Code](https://claude.com/claude-code) is how I work on all of this. Most of the time it runs on Anthropic's models, in the desktop app or from my phone. The `cloud-code` command runs the same tool on DeepSeek through the gateway, under its own budgeted key, and is paused along with DeepSeek. [Coding stack](/projects/coding-stack/#claude-code) covers both.

## Getting in and out

- **[Tailscale](https://tailscale.com/)** is how I reach all of it away from home. The n8n editor, the gateway and the assistant's page are open only to my own network and my own devices.
- **Two public paths.** Tailscale Funnel publishes n8n's production webhooks and the GitHub webhook that starts CI, and nothing else. The memory's webhook refuses calls that arrive that way, even with the right token.
- **Chroma stays hidden.** It has no login, so only n8n's Docker network and the machine it runs on can reach it.

## Watching it

- **One Grafana for every machine.** It shows requests per model, spend per day, each key's budget, and how fast the local models answer.
- **A metrics proxy in front of each Ollama.** Ollama only reports its speed inside each reply, so a small proxy passes requests through and records those numbers.
- **Logs in one place.** Loki keeps the servers' logs for 30 days, searchable from Grafana.

## What changed since November

- **The local models moved onto the server.** They used to be split between the server's CPU and my PC's graphics card, which only answered while the PC was awake. Now they share a card in the server, which is always on.
- **The coding agent is gone**, and its models with it. [Coding stack](/projects/coding-stack/#what-i-stopped-using) has the story.
- **Vertex AI is paused.** The only cloud models in use are Claude's.
- **The search over my infrastructure repos is gone too.** Agents read my docs site as plain Markdown instead.

## What's next

A hard monthly limit on all paid models together. Today each key has its own budget, and the limit on the whole Google project is only an email. With the switch in place, reaching the cap turns the paid models off until I turn them back on, and the local ones keep working.
