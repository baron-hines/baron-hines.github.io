# Instructions for AI agents

For any AI agent working in this repository. The sections down to "This repo"
are the same in every repo (in a public repo, without links to the
private docs site and docs repo), from the docs repo's
`templates/repo/AGENTS.md`;
change them there and in every repo together.

## Working method

- **Instructions come first.** Repo files like this one, `CLAUDE.md`, and the request itself take precedence over any skill or general habit. A skill only fills in what they leave open.
- **Verify before you claim.** Don't say a change works, a test passes, or a task is done until you have run the check in this session and read its output. Say what you could not verify.

## Attribution

Everything an AI agent puts on GitHub says that an agent made it, and with which model.

**PR descriptions and comments** (issue comments, PR comments, review comments) end with one footer line:

```
· Generated with <agent> · <model> ·
```

- **`<agent>`**: the tool doing the work, as a link if it has a page: OpenHands, opencode, Codex, Claude Code, and so on.
- **`<model>`**: the model actually answering, as the tool or its proxy reports it. Name the real model, not an alias, whenever the real name can be read.
- Read the model right before posting, never from memory or an earlier step. If it can't be read, leave it out rather than guess.
- One footer only. Don't add one if the text already ends with one.

**Commit messages** end with a trailer, by the same rules:

```
Co-Authored-By: <agent> <model> <email>
```

Use the tool's own no-reply address if it has one; otherwise the address the commit is made with.

## Docs

- The docs site, on the owner's home network, is the source of truth for what each feature and component is and how to use it. This repo's docs say how to build its code and link there for the rest.
- **Read the docs as Markdown, never in a browser.** With a checkout of the docs repo on this machine (usually beside this one), `git fetch` there, then search `main` with `git grep -n <words> origin/main -- docs`. Without one, `curl` the docs site's `/llms.txt`, which has one line for each page with its Markdown address.
- A change to this repo's docs and to the matching page on the docs site go together: the same go, with a pull request in each repo opened at the same time.
- Features, suites and components use their slugs from the docs repo's registry. Don't invent new ones here.
- New docs and plans start from the docs repo's templates.

## Merging pull requests

Merge pull requests with a merge commit (`gh pr merge --merge`), not squash or rebase. Squashing rewrites a branch's commits into one new commit, so any branch started from it then conflicts with `main` over changes that are already there.

## This repo

[README.md](README.md) is the reference for how the site is built and published. Read it first.

### Setting up a worktree

A new worktree, from `git worktree add` or a `.claude/worktrees/` checkout, starts with an empty `themes/` folder and no `node_modules`. `themes` is a git submodule, and a worktree doesn't check submodules out. Without it, `npm run build` stops with "The themes repo has no neon-terminal/README.md". Before building or viewing a page, run this in the worktree:

```powershell
git submodule update --init themes
```
```powershell
npm ci
```

`npm run check` passing doesn't show that a page renders correctly. Before merging a UI change, build it and look at the page in light and dark mode and at a narrow width, as [Running it locally](README.md#running-it-locally) describes.

### Asking the owner to review a change

When you start a local preview server (`npm run dev` or `npm run preview`) and then wait for the owner to look at a change, open the page in the in-app browser right away, then tell them the URL. Use the port the server reports, for example `http://localhost:4322/about/` for the About page. Don't make them go looking for it.

### Writing posts and project pages

Follow [Rules that protect the site](README.md#rules-that-protect-the-site). `npm run privacy-check` catches private IP addresses, email addresses and token prefixes. It doesn't catch hostnames, ports, domains, account or project IDs, or file paths, so leave those out by hand.

`privacy-check` scans `dist/`, and a post with `draft: true` isn't built into `dist/`. A draft is never checked until it's published. Before removing `draft: true`, run `npm run build` and `npm run privacy-check` with the post published, and read it once more against the rules.

The owner approves anything under `src/content/` before it goes live, because it publishes their writing.
