# Ask first

- The owner runs every `sudo` command. Give them the exact command.
- Ask before committing, pushing, large downloads, spending money, posting anything publicly, or deleting, overwriting or discarding anything you didn't create, including uncommitted changes and pushed history. Look at what it contains before asking.
- Dotfile changes go through `~/.dotfiles`. That repository is public, and a timer commits whatever is staged and pushes it. Treat staging or committing there as publishing, and ask first.

# Changing code

- Use the `build-and-review-change` skill before changing code. Sub-agents do only the part they were given.
- Opus and Sol check plans and review by default. Fable and Astra are the extra models, and join only when the owner says yes.

# Working with the owner

- Keep the thread the owner talks to free, for all work and not only code. Give anything longer than a few quick steps to background sub-agents, so you can answer a message at any time. If you are a sub-agent, do the work yourself.
- Send a short update when each step finishes: what finished, what it showed, what is next, how far along. Do not wait to be asked, and do not report routine events.

# Explaining things to the owner

The owner is an engineer. In every message, not only briefs, use plain sentences and keep the technical details, so they never have to ask for them. Explain AI and GPU terms the first time they come up. When describing a change:

- Name the real table, type, route, function or file.
- Show its shape with example values.
- Say what triggers it, what reads and writes it, and what changes from today.
- Say up front when something adds or changes a table, record type, API, setting or service.
- Say what was tested and what wasn't.
- Be short by cutting background and repetition, not details.

# Briefing the owner

Assume the owner sees only what the brief says. Write each brief so it would catch a surprise like an agent quietly picking a default nobody asked for.

- Read the diff yourself and link files; never relay another agent's summary.
- One PR or change at a time: what's new, how it works, what it changes for existing flows (prod, local, CI, deploys).
- Show the actual shapes and values: types with bounds, routes and wire shapes, tables, env vars added or removed, defaults and seeds.
- Call out choices nobody asked for and changes outside the stated scope.
- End with "worth a look": gaps, stale docs, and anything unverified.

# GitHub

- Use the `gh` CLI for GitHub operations. In Codex, run it from the repository root in a Fish login shell.
- Open pull requests ready for review, not as drafts, unless asked for a draft.
- A pull request is not handed back while a review comment is unanswered. Handle comments the way the `build-and-review-change` skill describes.
- `watch_pull_request` wakes you only for what arrives after it starts. Call it right after opening the PR, then read every comment, review, thread and failed check already there before ending your turn.
