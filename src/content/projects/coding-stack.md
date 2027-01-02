---
title: Coding stack
summary: How my code gets written and shipped. Claude Code on my PC, or started from my phone and working in Coder workspaces, a kanban board the agents keep current over MCP, and a home Forgejo that checks every change and deploys it to three machines.
status: active
featured: true
tags: [claude-code, coder, kanzo, forgejo, tailscale, mcp, ci]
---

This is how I build things: the home servers' repos, my PC's setup, this site, and my work on [Roundhouse](https://github.com/roundhouse-rb/roundhouse). Claude Code writes most of the code, in sessions I start and steer. Everything around those sessions runs at home: the board that tracks the work, the workspaces for the heavy builds, the CI that checks it, and the deploy that ships it. GitHub holds the code and the PRs.

[Local AI stack](/projects/local-ai-stack/) covers the models. This page covers how the work moves.

<img class="illustration" src="coding-stack.svg" alt="Overview of the coding stack: my PC (Claude Code, as the desktop app and in a terminal), an always-on mini PC (the Claude Code hub) and the home server (Forgejo, Kanzo, LiteLLM, Docker stacks, Coder workspaces) on one Tailscale tailnet, with Anthropic, GitHub and Vertex AI (paused) in the cloud.">

The pieces:

| Piece | What it does here |
|---|---|
| **Claude Code** | Writes the code: in the desktop app, in a terminal, or on an always-on hub I reach from my phone |
| **[Coder](https://coder.com/)** | Runs the development workspaces the hub's sessions work in |
| **[Kanzo](https://github.com/emanuele-em/kanzo)** | The kanban board for all the work. People and agents both use it, the agents over MCP. |
| **[Forgejo](https://forgejo.org/)** | Runs CI on copies of the GitHub repos, reports the results on the PR, and deploys on merge |
| **[OpenBao](https://openbao.org/)** | Keeps the passwords and keys for most of the services, outside git |
| **[Tailscale](https://tailscale.com/)** | Connects my machines, and opens the two doors the internet needs |

## How a change goes

```mermaid
flowchart TB
  subgraph write ["Write"]
    direction LR
    plan["Plan<br/>in the docs repo"] --> cards["Cards<br/>on Kanzo"] --> session["Claude Code<br/>session"] --> pr["PR on GitHub"]
  end
  subgraph ship ["Ship"]
    direction LR
    ci["Forgejo<br/>checks"] --> merge["I merge"] --> deploy["Deploy"] --> discord["Discord<br/>✅ or ❌"]
  end
  write --> ship
```

1. **A plan.** Work that takes more than one PR starts as a plan file in my docs repo, whichever repos it changes. A plan has a goal, numbered decisions with their reasons, and phases with the checks that prove each one. Its file moves through four folders: planning, waiting, executing and completed. An agent writes the plan, and it stays in planning until I approve it.
2. **Cards.** Filing the plan's cards on Kanzo is Phase 0. Each phase usually gets one card, tagged with the plan, and `waits_on` links set the order.
3. **A session.** I start a Claude Code session on a card. It moves the card to *doing*, works in its own git worktree on its own branch, and comments on the card as it goes.
4. **A PR.** The session opens a PR and puts its link on the card. Every commit and PR says which model wrote it.
5. **Checks.** Forgejo runs them on every push. The results show on the GitHub PR, and a red check goes back to the session to fix.
6. **Merge and deploy.** I review and merge, as a merge commit, never squashed. The merge runs the checks again and then deploys.
7. **Done.** The session checks the change where it runs, then moves the card to *done* and ticks it off in the plan.

The docs change in the same go as the code. A private docs site describes every machine, service and feature, and a PR that changes how something works comes with a PR to its page there. Agents read that site as plain Markdown, from one index file that lists every page.

## Claude Code

[Claude Code](https://claude.com/claude-code) is where nearly all the code comes from.

**The desktop app's Code tab** is the main way I use it. Each task gets its own session and its own git worktree, so several run at once without touching each other's files. A session can work in more than one repo when a change spans them. It also has a browser it can drive, to check a page it just built.

**`claude` in a terminal** is the same tool. Run plainly, it uses Anthropic's models like the app.

### From my phone

A small always-on mini PC runs Claude Code's [Remote Control](https://code.claude.com/docs/en/remote-control) in a container I call the hub. I start a session from the Claude app on my phone or from claude.ai, with my PC off, and the work happens at home.

```mermaid
flowchart LR
  phone["Phone or<br/>claude.ai"] --> anth["Anthropic"]
  subgraph home ["Home"]
    direction LR
    hub["Claude Code hub<br/>mini PC"] --> coder["Coder"] --> ws["Workspaces<br/>in their own VM"]
  end
  hub -- "outbound only" --> anth
  ws -- "branches, PRs" --> gh["GitHub"]
```

- **Nothing connects in.** The hub keeps an outbound connection to Anthropic, so it needs no open port.
- **The work happens in workspaces.** The hub has no project tools of its own. Coder builds a workspace from a repo's own dev container file, and the session runs its commands there over SSH.
- **The workspaces have a VM to themselves.** These projects need Docker inside the workspace, which makes a workspace root on the machine it runs on. So that machine runs nothing else, and Coder and its database are on another one.
- **It can push but not ship.** The workspaces' GitHub token covers five repos. Sessions push branches and open PRs, and they're told never to merge.

Most of this is for Roundhouse, a compiler written in Rust, where one compile of its library peaks at about 12 GB of memory. Its development environment is public, as [roundhouse-devcontainer](https://github.com/baron-hines/roundhouse-devcontainer).

### On other models

Two PowerShell launchers run Claude Code on a model behind my own gateway instead of Anthropic's. They're set up for DeepSeek V4.1 Flash on Vertex AI, which I've paused as of January 2, 2027. For now, all my coding runs on Anthropic's models.

```mermaid
flowchart LR
  subgraph pc ["My PC"]
    direction LR
    cc["cloud-code"] --> proxy["schema proxy"]
  end
  mem["Shared memory"] -- "known pitfalls" --> cc
  proxy --> gw["LiteLLM<br/>cloud-manual-coder"] --> ds["DeepSeek<br/>on Vertex AI<br/>(paused)"]
```

- **`cloud-code`** starts a session in a new worktree, with a key of its own and a 30-day budget.
- **`roundhouse-code`** does the same inside the Roundhouse dev container.

DeepSeek needs some help in a tool built for another model, and `cloud-code` adds it:

- **A schema proxy** strips out the patterns in Claude Code's tool schemas that Vertex AI rejects.
- **A brief from the [shared memory](/projects/local-ai-stack/#shared-memory)** goes into the system prompt, listing the mistakes this model is known to make on this PC.
- **A guard hook** refuses a tool call with corrupted arguments before it runs.
- **Large built-in tools I don't use are off.** That cuts the first turn from about 44,000 tokens to about 20,000.

### The rules every session follows

- **A global `CLAUDE.md`** holds my own rules. Sign every commit and PR with the real model's name. Leave the local clone on an up-to-date `main` when the work is done. Plan a change to one machine's repo across its siblings.
- **Each repo has an `AGENTS.md`**, and `CLAUDE.md` just points to it, so other agents read the same file. Most of it is identical in every repo, and a script copies it out from one template. The last section is the repo's own: how to set up a worktree, which checks to run, what never to publish.
- **Skills** cover the jobs that repeat. One writes PR descriptions in a fixed shape. Another strips the tells of machine writing out of anything I'll publish, this page included.

### Watching it

Claude Code sends its usage to Prometheus over OpenTelemetry: tokens, estimated cost, sessions, active time and lines changed. A Grafana dashboard shows it, with the desktop app and the terminal counted apart. The transcripts go home too, where a local model reads them for [a weekly report](/projects/local-ai-stack/#learning-from-the-chats).

## Kanzo, the board

[Kanzo](https://github.com/emanuele-em/kanzo) is a small kanban board in Rust, with an MCP endpoint built in. It's meant to run on a laptop. Mine runs in a container on the home server, so every machine shares one board.

```mermaid
sequenceDiagram
  participant Me
  participant CC as Claude Code
  participant K as Kanzo
  participant GH as GitHub
  Me->>CC: Work on the next card
  CC->>K: next_task
  K-->>CC: The card and its plan
  CC->>K: Move to doing
  CC->>GH: Push, open PR
  CC->>K: Add the PR link, move to review
  Me->>GH: Merge
  CC->>CC: Check it where it runs
  CC->>K: Move to done
```

- **One board, a project per feature.** A feature is something I use all this for, named by what it does for me, like `get-media` or `remote-access`. The list of features lives in the docs repo, and each one is a project on the board. New ideas wait in an `ideas` project until they belong to a feature. Tags say which plan a card belongs to (`plan:<topic>`) and which other features it touches (`feature:<slug>`).
- **Agents keep it current.** The MCP server tells every agent that connects to move its card, comment on what it did, and add the URL of any PR it opens. Agents used to stop at *review* and leave *done* to me. Now a session that has checked its own work closes the card. Cards marked for a person are still mine.
- **The cards are the plan's status.** A plan also has a checklist of what was checked, and the two move together: ticking an item means moving its card in the same change.
- **No logins, so never public.** Kanzo has no accounts. It's open to my own network and the tailnet only.
- **Backed up as readable pages.** Every 15 minutes, a Forgejo workflow copies the board's database. If anything changed, it renders the board as linked Markdown pages and commits them to a private repo. The same job clears cards that have been done for 30 days.

## Forgejo, the CI

GitHub keeps the code and the PRs. A self-hosted [Forgejo](https://forgejo.org/) runs the checks and the deploys on my own hardware, for eight of my repos. This site is an exception: GitHub Actions builds it, because GitHub Pages hosts it.

```mermaid
flowchart TB
  gh["GitHub"] -- "webhook" --> sync["sync service"]
  sync -- "push branches" --> fj["Forgejo"]
  fj --> ci["Check runners<br/>in containers"]
  fj --> dep["Deploy runners<br/>one per machine"]
  ci -- "status" --> gh
  dep --> srv["Home server"]
  dep --> mini["Mini PC"]
  dep --> pc["My PC"]
  dep -- "result" --> disc["Discord"]
```

- **Copies of the GitHub repos.** A small sync service fetches each repo from GitHub and pushes its branches and tags into Forgejo. It runs every two minutes, and right away when GitHub's webhook says something changed. Forgejo's copies have no issues or PRs, and nobody pushes to them by hand.
- **Runners kept apart.** Checks run in containers on a Docker daemon of their own, so a job can't see the server's real containers. `main` has its own runner, so a merge never waits behind branch pushes. The long Roundhouse builds have separate runners with their own caches.
- **The checks.** Tests, shell linting, `docker compose config` for every stack, the Prometheus rules, the dashboards, the systemd units, and a secrets scan. Each check is one script, and runs the same by hand as in CI.
- **Results on the PR.** Each check shows as a status on the GitHub commit. The PR description also gets a CI table that the runs keep up to date, with a column for the PR's own commit and, once merged, one for `main`.
- **A preview for docs.** Each open docs PR gets its own copy of the docs site, and the PR's description links every page it changes. A merge publishes within about two minutes.

### Deploys

A merge deploys only if every check passed. It restarts only what changed and waits for it to be healthy. If something isn't, the last good commit goes back. Each deploy posts a ✅ or ❌ in a Discord channel.

- **The home server** is a [Proxmox](https://www.proxmox.com/) host, with its services split across containers and VMs. A merge updates the Docker stacks that changed. A few things are still deployed by hand: Coder, because a restart interrupts whoever is using it, and Forgejo, because it's the one running the deploy.
- **The mini PC** runs Proxmox too. There a merge can also create a new container or VM from a file in the repo, or change the firewall. A firewall change starts a two-minute timer that puts the old rules back unless a new SSH connection gets through, so a bad rule can't lock me out.
- **My PC** deploys itself from a small runner. If it's off, the newest merge waits until it's back on and I've signed in.
- **Secrets stay out of git.** Most services read theirs from a file written out of OpenBao, which logs every read. CI scans each change for secrets too.

## Tailscale, the network

[Tailscale](https://tailscale.com/) puts my PC, the servers and my phone on one private network, wherever they are. Nothing is forwarded on the router.

```mermaid
flowchart LR
  subgraph net ["Internet"]
    ghw["GitHub webhooks"]
    n8nw["n8n webhook callers"]
  end
  subgraph tn ["Home and tailnet only"]
    apps["Kanzo, Forgejo, Coder,<br/>Grafana, the docs"]
  end
  ghw --> funnel["Funnel<br/>two paths"]
  n8nw --> funnel
  funnel --> server["Home server"]
  apps --> gateway["Gateway<br/>HTTPS"] --> server
```

- **A name for each app.** One nginx gateway gives the board, the CI, the dashboards and the docs a name each on my own domain, with a real certificate. At home the router answers those names with the gateway's local address. Away from home they lead to its Tailscale address, which only my own devices can reach.
- **Funnel, for what has to be public.** Two paths are on the internet: GitHub's webhook for the repo sync, which turns away any call without GitHub's signature, and n8n's production webhooks. They have a port of their own, because every path on a Funnel port is public.
- **The policy and the DNS are code.** The tailnet's access rules and the domain's records live in one repo. CI tests each change on the PR, or previews it, and applies it on merge. Tailscale's CI step used to sign in through GitHub with no stored secret. That doesn't work from Forgejo, so since the move it uses an OAuth client limited to the policy file.

## What I stopped using

Until the end of December I had a second way to get code written. I put a label on a GitHub issue, and a coding agent on the server worked on it in a sandbox, asked me questions in Discord and opened a draft PR. A loop on top of it had one model plan and check while others wrote.

I retired both on December 31. By then they were hardly used: the last job ran on December 22, and the last run of the loop was on December 1. Coding now starts with me, at my PC or from the hub.

## What's next

A workspace for the machines themselves. From my phone I can work on Roundhouse, but a change to the servers still needs my PC to check the result. A plan I'm still reviewing adds one Coder workspace with every machine's repo and read-only access to what's running.
