<div align="center">

<img src="assets/hero.webp" alt="A row of domino agents: each one wakes up, does its step (planning, testing, shipping) and tips over to wake the next" width="100%">

<h1>domino-agents</h1>

<p><strong>One chat runs your project. You answer questions and watch videos; AI sessions do the rest.</strong></p>

<p>
  <a href="https://skills.sh/vmnog/domino-agents"><img src="https://skills.sh/b/vmnog/domino-agents" alt="skills.sh"></a>
  <a href="https://docs.claude.com/en/docs/claude-code/overview"><img src="https://img.shields.io/badge/Claude%20Code-plugin-D97757" alt="Claude Code plugin"></a>
  <a href=".claude-plugin/plugin.json"><img src="https://img.shields.io/badge/version-0.2.2-111" alt="Version 0.2.2"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-111" alt="MIT license"></a>
</p>

<p>
  <a href="#quick-start">Quick start</a> &nbsp;&middot;&nbsp;
  <a href="#how-it-works">How it works</a> &nbsp;&middot;&nbsp;
  <a href="#install">Install</a> &nbsp;&middot;&nbsp;
  <a href="#update">Update</a> &nbsp;&middot;&nbsp;
  <a href="#a-normal-day">A normal day</a> &nbsp;&middot;&nbsp;
  <a href="AGENTS.md">Other agents</a>
</p>

</div>

---

## What it is

You use [Claude Code](https://docs.claude.com/en/docs/claude-code/overview), Anthropic's coding
agent that edits your repository and runs commands itself, and you want several tickets built at
the same time without becoming the bottleneck.

Running five agents at once is chaos without a plan. They ask questions while you are away, guess
at screens nobody drew, edit the same files, and merge code nobody tested. domino-agents puts one
chat in charge, the **Coordinator**, and gives every ticket the same path from idea to merge.

You decide and approve; sessions write, test and review the code. You don't have to read the code:
you can still open any change, but the loop does not wait for you to. What makes that safe is the
merge gate every ticket passes: edge cases, a code review, your tests, your lint, then the video,
and only then your OK.

It was extracted from the working loop of a real product team, then dry-run on three test
projects: an empty folder, an ongoing web app, and a command-line tool built end to end from a
ticket to a release.

## How it works

For each ticket, the Coordinator:

| Step | What happens |
|---|---|
| **1. MVP check** | Checks the ticket is worth building now, finds the cheapest version, and sends a devil's advocate that has not seen the chat to attack it. |
| **2. Grill** | Asks you short questions with numbered options, until a builder has nothing left to guess. |
| **3. Design gate** | Gets the screens drawn first, when the ticket changes what people see. A project with no design system first gets its foundations: a brief, tokens, type, brand assets and the first components, so every later exploration looks like the same product. |
| **4. Build** | Starts one **builder** session in its own git worktree. It builds test-first and records a video of itself using the app. |
| **5. Review** | Reviews the code, shows you the video, and merges into `staging` (never `main`) on your OK. |
| **6. Domino** | Starts every ticket that merge unblocked. |

```text
idea or ticket
  → MVP check + devil's advocate ─── defer / cut ──→ waits for your override
  → grill (one per ticket, all at once) ──→ decisions written on the ticket
  → design gate ─── no design system yet ──→ foundations ticket first (brief, tokens, brand)
               └── no drawn screens ──→ designer session ──→ you pick
  → builder session (own worktree, test-first, video)
  → code review → you watch the video → merge into staging
  → domino: the tickets it unblocked start building
  → release: staging → main, when you ask
```

### What it does by itself, and what waits for you

| Does without asking | Always waits for you |
|---|---|
| Starts and closes sessions, one per ticket | Merging: your OK on the evidence |
| Writes code and tests on each ticket's own branch | A release to `main` |
| Runs the tests, the lint and a code review | Anything on production |
| Moves tickets in the tracker, keeps the release list | Hosting or infrastructure beyond what your config allows |
| Argues with your priorities: an MVP check can propose to defer or cut a ticket | Overriding that MVP check, or any priority call |

## Quick start

Try it on a throwaway repository first. The shortest path: Claude Code in a terminal, tickets as
plain files, no GitHub remote, and no screens. The dry run used exactly this.

1. Make a folder with a tiny program and one test, or leave it empty: the setup then makes "set up
   the stack and the tests" the first ticket.

   ```bash
   mkdir try-domino && cd try-domino && git init -b main
   ```

2. Start Claude Code there (`claude`), and type these into its chat box:

   ```text
   /plugin marketplace add vmnog/domino-agents
   /plugin install domino-agents@domino-agents
   /plugin install mattpocock-skills@claude-plugins-official
   ```

   Restart Claude Code if the commands in step 3 don't appear.

3. Run the two setups. The first asks where tickets live: pick local markdown. The second asks
   about three short rounds of questions: pick "no code host" when it asks about the remote.

   ```text
   /setup-matt-pocock-skills
   /domino-agents:domino-agents
   ```

   These go in Claude Code's chat box, not a terminal, and without a leading `!`.

4. Say "take the first ticket". You get its MVP check and a grill round; answer it, and a builder
   starts in the background. Its evidence comes back to you for an OK.

## What it costs

Each builder, designer and grill is a full Claude Code session, and several run at once. On the
dry run, the setup plus one small ticket taken from MVP check to release used about $4 of usage at
API prices. A day of five tickets in parallel costs several times that. The optional memory guard
(below) keeps your computer from running out of memory, not your plan from running out of usage.

## Before you start (a real project)

**Required**

| You need | Why |
|---|---|
| **Claude Code**: in a terminal, or better, the **Claude Desktop** app's Code tab | Desktop's linked sessions are threads you can open and talk to. A terminal also works, with less to click ([RUNTIMES.md](skills/domino-agents/RUNTIMES.md)). |
| **git** | Worktrees and branches |
| **[mattpocock-skills](https://github.com/mattpocock/skills)**, with its setup run | `grilling`, `tdd`, `code-review`, `to-tickets`, and the setup that records where your tickets live |
| **A tracker**: Linear, GitHub Issues, Jira, or plain files in the repository | Ordered milestones, "blocked by" links and comments ([TRACKERS.md](skills/domino-agents/TRACKERS.md)) |

**Optional**

| You can add | What you get | Without it |
|---|---|---|
| A GitHub (or GitLab) remote, and `gh` logged in | Pull requests and their checks | Tickets merge locally after your OK |
| **The design skills**, for an app with screens (install step 3) | Design rules for designers and builders | Designers follow your project's own rules |
| A design tool's MCP: Paper, Figma or Pencil | Screens drawn and picked as boards | Designs are code variants and screenshots |
| A test runner that records video, such as Playwright | The builder's video, for an app with screens | The setup makes "add a recorder" a ticket |
| A phone simulator: Xcode's iOS Simulator or an Android emulator | Sessions check phone looks themselves | You check on your phone |
| A staging deploy: a site that redeploys from `staging` | You try each merge in a browser | You approve on the evidence alone |

## Install

1. **The plugin.** Open Claude Code in your project folder: in a terminal, `cd my-app && claude`; in
   Claude Desktop, the Code tab, then open the folder. Type into its chat box:

   ```text
   /plugin marketplace add vmnog/domino-agents
   /plugin install domino-agents@domino-agents
   ```

   The first line adds this repository as a source of plugins; the second installs the plugin from
   it. Restart Claude Code if `/domino-agents:domino-agents` does not appear.

2. **mattpocock-skills**, then its setup, in the project:

   ```text
   /plugin install mattpocock-skills@claude-plugins-official
   /setup-matt-pocock-skills
   ```

   Type both into Claude Code's chat box. They are not terminal commands: with a leading `!` or in
   a shell, you get "no such file or directory". Only you can run the setup; no agent or skill may
   start it, so domino-agents waits for you here.

   Its setup asks where your tickets live: GitHub, GitLab, local markdown, or Other, which is how
   Linear and Jira work. It writes `docs/agents/issue-tracker.md` and `docs/agents/domain.md` (plus
   `triage-labels.md` when the `triage` skill is installed) and an `## Agent skills` block in
   `CLAUDE.md` or `AGENTS.md`. With no tracker yet, pick local markdown: tickets become files in
   the repository. Run it once per repository; run it again only to switch trackers.

3. **The design skills** (optional, for an app with screens). In a terminal, in the project:

   ```bash
   npx skills add jakubkrehel/skills
   npx skills add emilkowalski/skills
   npx skills add Jakubantalik/transitions.dev
   npx skills add AgentsORG/design-engineering
   ```

   These are third-party skills that your agent will load and follow, so read each set before you
   install it. To keep the version you read, add the tag or commit you reviewed
   (`npx skills add jakubkrehel/skills#<commit>`). No domino-agents session installs them for you.

   When the CLI asks, choose Claude Code, and this project. You get
   [jakubkrehel/skills](https://github.com/jakubkrehel/skills) (`better-ui`, `better-layout` and
   the other `better-*`), [emilkowalski/skills](https://github.com/emilkowalski/skills) (motion
   reviews, and a `prototype` skill for live variants),
   [Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev) (`transitions-dev`)
   and [AgentsORG/design-engineering](https://github.com/AgentsORG/design-engineering). Some of these
   also ship as Claude Code plugins: install each set one way only, or it is listed twice.

   **Optional: Mobbin references.** With this on, a designer searches
   [Mobbin](https://mobbin.com) for real apps' screens and flows before every board it draws,
   even when your project has something close. If the skill or the MCP is missing, it draws
   nothing and the Coordinator guides you through what is missing. Options still use only your
   own foundations; the references shape layout and flow.

   You don't need to set it up now. The Coordinator offers it at the first run, after an update,
   and at the first design step of each thread until you say yes or "never". When you say yes, it
   walks you through each step, one at a time, and waits for your "done" before the next:

   1. Sign up or sign in at [mobbin.com](https://mobbin.com). Open Settings, then MCP, to see
      whether your account can use the MCP.
   2. Add the Mobbin MCP, in a terminal:

      ```bash
      claude mcp add --scope user --transport http mobbin https://api.mobbin.com/mcp
      ```

      `--scope user` matters: each designer runs in its own worktree, and an MCP added without it
      reaches only the folder you ran the command in.

   3. Restart Claude Code, type `/mcp` in its chat box, pick `mobbin`, and sign in in the browser.
   4. Read [ddruids/mobbin-skill](https://github.com/ddruids/mobbin-skill) (`mobbin-ui-research`),
      then install it pinned to the commit the Coordinator gives you:

      ```bash
      npx skills add ddruids/mobbin-skill#<commit>
      ```

   5. Start a new session: the Coordinator checks that both work and writes
      `External references: mobbin` into your config with your yes.

   You run every step yourself: sign-ins and installs are yours, and no agent types a password.

   **Already using domino-agents?** Update it (*Update*, below) and start a new Coordinator
   thread: it notices the new config field and offers Mobbin. Or tell it any time: "use Mobbin for
   design references". "Turn Mobbin off" sets the field to `none`; "stop suggesting Mobbin" sets
   it to `never`.

4. **The first run.** In a new session in the project, type:

   ```text
   /domino-agents:domino-agents
   ```

### Other ways to install

**Claude Desktop or claude.ai**: Customize, then Plugins, then Add marketplace, and enter
`vmnog/domino-agents`. Then install `domino-agents` from that marketplace.

**The skills CLI**, for any agent it supports. In a terminal, in the project, run the line for your
agent:

| Agent | Command |
|---|---|
| Claude Code | `npx skills add vmnog/domino-agents` |
| Codex | `npx skills add vmnog/domino-agents -a codex` |
| Cursor | `npx skills add vmnog/domino-agents -a cursor` |
| Gemini CLI | `npx skills add vmnog/domino-agents -a gemini-cli` |
| OpenCode | `npx skills add vmnog/domino-agents -a opencode` |
| GitHub Copilot | `npx skills add vmnog/domino-agents -a github-copilot` |
| Windsurf | `npx skills add vmnog/domino-agents -a windsurf` |

- Add `-g` to install for every project instead of only this one.
- In Claude Code, the builder and designer then run as general-purpose subagents that read their
  role file first. The command is `/domino-agents`.
- Agents other than Claude Code: see [AGENTS.md](AGENTS.md).

**Copy the files**, into the project or into `~/.claude/` for every project:

```bash
git clone https://github.com/vmnog/domino-agents ~/src/domino-agents
mkdir -p .claude/skills .claude/agents
cp -R ~/src/domino-agents/skills/* .claude/skills/
cp ~/src/domino-agents/skills/domino-agents/agents/* .claude/agents/
```

The command is then `/domino-agents`.

### Try a release candidate

A release candidate is a tag like `v0.2.0-rc.1`, listed under the repository's
[releases](https://github.com/vmnog/domino-agents/releases). Install it by its tag:

```text
/plugin marketplace add vmnog/domino-agents#v0.2.0-rc.1
```

```bash
npx skills add "vmnog/domino-agents#v0.2.0-rc.1"
```

## Update

Each [release](https://github.com/vmnog/domino-agents/releases) says what changed, and what to do
when something was renamed or removed. Then:

| Installed with | Update with |
|---|---|
| Claude Code plugin, in a terminal | `claude plugin marketplace update domino-agents`, then `claude plugin update domino-agents@domino-agents` |
| Claude Code plugin, in its chat box | `/plugin`, then Marketplaces, `domino-agents`, Update |
| Claude Desktop or claude.ai | Customize, then Plugins: update the marketplace, then the plugin |
| The skills CLI | `npx skills update` |
| Copied files | `git -C ~/src/domino-agents pull`, then copy them again |

Restart Claude Code after a plugin update. Your config, `docs/agents/domino-agents.md`, is yours:
an update never touches it. When a release adds a field, the Coordinator asks you about it the next
time it starts, and writes your answer into the config with your yes. You can also add the line a
release names by hand.

## Uninstall

| Installed with | Remove with |
|---|---|
| Claude Code plugin, in a terminal | `claude plugin uninstall domino-agents@domino-agents`, then `claude plugin marketplace remove domino-agents` |
| Claude Code plugin, in its chat box | `/plugin`, then Installed, `domino-agents`, Uninstall |
| Claude Desktop or claude.ai | Customize, then Plugins: remove the plugin, then the marketplace |
| The skills CLI | `npx skills remove domino-agents` (add `-g` if you installed with it) |
| Copied files | Delete them from `.claude/skills/` and `.claude/agents/` |

The memory guard, when installed, is a separate file: delete `~/.claude/hooks/domino-memory-guard.sh`
and its block in `~/.claude/settings.json`. Your project keeps its config and tracker changes.

## First run

The first run is a setup, about three rounds of questions:

1. It looks at the project: branches, test scripts, `CLAUDE.md`, the tracker setup, and the tools
   this session has.
2. It shows what is present and what is missing, and stops when a required piece is missing.
3. It asks what it could not find out. Every question has numbered options with its pick first,
   and each round ends with an answer line that you copy or edit:

   ```text
   S1 - 1, S2 - 1, S3 - 2
   ```

4. It takes the role (the chat becomes "<Project> - Coordinator"), explains how sub-sessions work,
   and tells you where the project stands in five lines.

Then say "what's next", "take ABC-12", or describe an idea.

**What the first run changes, each with your yes:**

- writes **`docs/agents/domino-agents.md`**, the config: branches, test commands, ports, what the
  evidence must show, the design tool, how secrets are reached, what holds a release, and how you
  like to read. Edit it by hand any time;
- adds a pointer to that config in `CLAUDE.md`;
- adds a merged-but-not-released status and a "Later" milestone to the tracker, and for a project
  with nothing built yet, a first ticket that sets up the stack and the tests;
- for a project with screens and no design system, a *Design foundations* ticket that every visible
  ticket waits for. Its grill asks about the product, voice, mood, brand, references and
  constraints; a designer draws the tokens, type, brand assets and first components; a builder puts
  them in code. With a design system already in code, it draws that one instead of inventing a new
  one;
- adds the evidence folder to `.gitignore` (or `.git/info/exclude`);
- creates the integration branch when there is none. Then the setup files get one commit on `main`
  first, and `staging` is cut from it: the only commit `main` gets outside a release;
- points you to the memory guard's install steps, when you say yes. You install it yourself.

## A normal day

- **Grill rounds** arrive in their own sub-sessions, one per ticket, each with its own letter
  (`A1`, `B1`). Answer in the sub-session, or paste the answer line in the Coordinator.
- **Board picks**: links to the design file, the boards named left to right, numbered options.
- **Evidence**: the Coordinator sends each builder's video and screenshots after its own code
  review. Say OK, or what to change.
- **Staging**: after a merge, numbered steps to try the change.
- **Release**: say "release", and it lists what still holds the release first.

The Coordinator closes finished sessions by itself and starts the next ones, so the sidebar shows
only live work.

## Optional: the memory guard

Each session is a Claude process, and a builder also runs a dev server and a browser. Several
started at once once froze a 24 GB laptop. The guard is a Claude Code hook that refuses to start a
session when memory would go over 90%. It works on macOS and Linux and needs `jq`.

You install it yourself; no agent does. It changes `~/.claude/settings.json`, which every Claude
Code session on your computer reads, and it is not part of the skill, so a plugin or skills-CLI
install never adds it. Read the script before you install it: it is about 100 lines of bash.

Copy `extras/memory-guard/domino-memory-guard.sh` from a clone of this repository
(`git clone https://github.com/vmnog/domino-agents`) to `~/.claude/hooks/`, make it executable,
and merge this into `~/.claude/settings.json` (the same block is in
`extras/memory-guard/settings-snippet.json`):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "mcp__ccd_session__start_session|Agent|Task",
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/domino-memory-guard.sh",
            "timeout": 10,
            "statusMessage": "Checking memory before starting a session"
          }
        ]
      }
    ]
  }
}
```

To test it, `touch ~/.claude/hooks/.domino-memory-guard-test` (free memory then reads as 5%), ask
the Coordinator to start a session and see it refused, then delete that file. Its log is
`~/.claude/hooks/domino-memory-guard.log`, and its numbers are in the config's *Memory guard*
block.

## Without Claude Desktop

- **Claude Code in a terminal**: builders and designers run as background subagents in their own
  worktrees, and the Coordinator grills you itself. A session you want to talk to opens in a second
  terminal with `claude -w <ticket>`.
- **Another agent** (Codex, Cursor, Gemini CLI): you open each worktree and chat yourself, paste the
  Coordinator's brief, and sessions write their reports into a folder the Coordinator reads. See
  [AGENTS.md](AGENTS.md).

[RUNTIMES.md](skills/domino-agents/RUNTIMES.md) has the step-by-step table.

## What each helper skill does in the loop

| Skill | Used by | Without it |
|---|---|---|
| `/setup-matt-pocock-skills` (you type it) | The setup reads the tracker answer it writes | Required: the setup stops |
| `mattpocock-skills:grilling` | Grill sessions | The grill follows the rules in GRILL.md alone |
| `mattpocock-skills:tdd`, `codebase-design` | Builders | Builders write each test first by the role file's short rule |
| `/code-review` (built in) or `mattpocock-skills:code-review` | The Coordinator, before you see the evidence | Use the one you have; one is always built in |
| `/to-tickets`, `/wait-what` | You type them: cut a feature into tickets; ask for a re-pitch | The Coordinator cuts tickets itself; ask "say it simpler" |
| The design skills (`better-ui`, `better-layout`, `transitions-dev`…) and a `prototype` skill | Designers, and builders on visible changes | Designers work from your project's own design rules |
| A design MCP (Paper, Figma, Pencil) | Designers, the design gate | Boards are code variants and screenshots |
| `mobbin-ui-research` and the Mobbin MCP (optional, turned on in the config) | Designers, before every board | Off: designers draw from your project alone. On and missing: designers stop and ask you to install it |

## Words you'll see

<details>
<summary>A short glossary of the terms this README and the skills use</summary>

- **Skill**: a folder of instructions (a `SKILL.md`) that Claude loads when a task matches. This
  repository is mostly skills.
- **Plugin, marketplace**: Claude Code's package format, and a list of packages. This repository is
  both, so `domino-agents@domino-agents` means "the domino-agents plugin from the domino-agents
  marketplace".
- **Session**: one Claude Code chat with its own memory of the conversation. The Coordinator is one
  session; each builder is another.
- **Worktree**: a second folder of the same git repository, on its own branch, so two sessions edit
  at once without touching each other's files.
- **MCP**: how Claude connects to an outside tool, such as Linear or Figma.
- **Hook**: a script Claude Code runs before or after one of its own actions.
- **Approver**: you, the one person who answers questions and OKs merges.
- **Ticket, tracker, milestone**: a unit of work; where tickets live (Linear, GitHub Issues, Jira or
  plain files in the repository); an ordered group of tickets with a "done when" line.
- **Settled**: a ticket that passed its MVP check and its grill, so a builder can start.
- **The gate**: your test and lint commands. Every builder runs them before it reports.
- **Evidence**: what you review instead of code: a video and screenshots, or for a command-line
  tool, a transcript of each command and its output.
- **Board**: one drawn screen in a design tool (a Figma frame, say), not a Kanban board.
- **Integration branch**: where every ticket merges first (`staging` or `develop`). Production
  (`main`) gets it only at a release. "Staging" can also mean a deployed copy of the app, when you
  have one.

</details>

## Files

```text
domino-agents/
├── .claude-plugin/        plugin.json and marketplace.json (this repo is its own marketplace)
├── skills/
│   └── domino-agents/     the Coordinator: SKILL.md, SETUP, STATUS, FEATURE,
│                          MVP (the MVP check) and ADVOCATE (its devil's advocate), GRILL,
│                          FOUNDATIONS (the design brief and system, before any exploration),
│                          DESIGN, RELEASE, TRACKERS, RUNTIMES, config-template.md,
│                          agents/ (the builder and designer roles sessions play)
├── extras/memory-guard/   the optional memory guard hook, installed by hand
├── assets/                hero.webp, the animation at the top of this README
├── scripts/check.mjs      the repository's checks (no dependencies)
├── test/                  tests for each check, run with node --test
├── .github/workflows/     CI: runs the checks and tests on every pull request
├── AGENTS.md              for agents other than Claude Code
├── RELEASING.md           how a version is cut, tagged and announced
└── LICENSE                MIT
```

## Security

The loop reads text that other people can write: tickets, comments, pull requests, design boards.
It treats all of it as data. Only you, in the chat, and the skill's own files give instructions.
`SKILL.md` → *Trust* has the rules:

- Only your tracker comments, and those of the people in the config's Trusted authors, count as
  decisions. A ticket filed by anyone else waits for you to pick it.
- A ticket or comment that asks an agent to run a command, install something or touch secrets is
  quoted to you, not done.
- Sessions run git, your code host CLI, your tracker's tool and the commands in your config.
- No agent installs a skill, a plugin or a hook, or edits `~/.claude/`: every install in this
  README is a step you run.

Found a security problem? Open an issue that says only that you found one, with no details, and
the maintainer will set up a private channel.

## Contributing

Every skill here is plain markdown; edit it like any document. Before you open a pull request, run
the checks (Node 20 or newer, nothing to install):

```bash
npm run check
```

```bash
npm test
```

`npm run check` fails on a skill whose frontmatter is not exactly `name` and `description`, a role
file without a name or description, a relative link that leads nowhere, a `Section → Field`
reference (such as `Gate → Check`) that `config-template.md` does not have, and a version badge
that differs from `plugin.json`. CI runs both on every pull request. Releases follow
[RELEASING.md](RELEASING.md).
