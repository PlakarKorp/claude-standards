# claude-standards

Claude Code conventions and enforcement for PlakarKorp repositories, kept in one
place so a rule is changed once rather than in forty repositories.

This repository is a **plugin marketplace**. Claude Code pulls it in the
background, so a push here reaches every developer without anyone editing a
config file.

## What it does

| Layer | Mechanism | Enforced? |
| --- | --- | --- |
| Conventions in context, every session | `SessionStart` hook prints `rules/*.md` to stdout | No — guidance |
| Formatting | `PostToolUse` runs `gofmt -w` on every Go file written | Yes, silently |
| `go vet` and `golangci-lint` findings | `PostToolUse` exits 2, findings go back to Claude | Yes, in-loop |
| Generated, vendored and lock files | `PreToolUse` denies the write | Yes, hard |
| Posting into GitHub conversations | `PreToolUse` denies the `gh` call | Yes, hard |
| Pre-PR review | `plakar-reviewer` subagent | No — advisory |
| Planning, writing and checking work | the roles in `agents/`, run by the lead | No — advisory |

The split matters. Prose in `rules/` is context: Claude tries to follow it and
mostly does. Only the hooks actually stop anything. Anything that can be a lint
rule belongs in `.golangci.yml`, not in `rules/`.

CI stays the authority. These hooks make Claude fix its own work inside the
turn; they do not replace `golangci-lint` in GitHub Actions.

## Layout

```
claude-standards/
├── .claude-plugin/marketplace.json   # the catalog
└── plakar-standards/                 # the plugin
    ├── .claude-plugin/plugin.json
    ├── hooks/hooks.json
    ├── rules/                        # injected at session start
    │   ├── 00-core.md
    │   ├── 05-process.md
    │   ├── 10-git.md
    │   ├── 20-go.md                  # only when the tree has a go.mod
    │   ├── 30-typescript.md          # only when the tree has a package.json
    │   └── 40-tests.md
    ├── scripts/
    │   ├── inject-rules.sh           # SessionStart
    │   ├── guard-paths.sh            # PreToolUse  Write|Edit
    │   ├── guard-github.sh           # PreToolUse  Bash
    │   ├── go-check.sh               # PostToolUse Write|Edit
    │   └── _lib.sh
    ├── agents/
    │   ├── lead.md                   # picks the workflow and the team, talks to the human
    │   ├── planner.md                # builds the plan for a topic
    │   ├── idea.md                   # ideas from what exists and what people want
    │   ├── reviewer.md               # second pair of eyes on a plan or on code
    │   ├── developer.md              # lands a plan step by step
    │   ├── stylist.md                # shape of the code, commits and PR prose
    │   ├── git-keeper.md             # shape of commits, PRs and their order
    │   ├── tester.md                 # validates the developer's tests, coverage
    │   ├── qa.md                     # end-to-end behaviour and contracts
    │   ├── security.md               # security issues, each one proven
    │   ├── doc-keeper.md             # documentation true to the software
    │   └── plakar-reviewer.md
    └── commands/
        ├── lead.md                   # /lead: this session acts as the lead
        └── standards-check.md
```

## Roles

The agents are roles a piece of work goes through. Each one runs as a subagent
or on its own:

```
claude -p --agent plakar-standards:stylist "Judge the change on this branch."
```

The lead picks a workflow and a team for the task and is the only one talking
to the human. Start a session as the lead with `--agent plakar-standards:lead`,
or type `/lead <the work>` in a session that is already running. Roles message
each other directly when the session can form an agent team
(`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`, interactive only); otherwise the
lead carries the messages.

## Installing

### Per developer, once

```
/plugin marketplace add PlakarKorp/claude-standards
/plugin install plakar-standards@plakar
```

### Per repository (recommended)

Commit `.claude/settings.json` to each repo. Claude Code adds the marketplace
and enables the plugin once the developer trusts the folder — no prompt, no
manual step. Copy it from [`settings-snippet.json`](settings-snippet.json).

This is also how outside contributors pick the conventions up: they clone the
repository, trust the folder, and the hooks are in place for their session. It
only works while this repository is readable to them, which is why it is public.

### Organisation-wide

On a Team or Enterprise plan, distribute this marketplace from
**Organization settings → Plugins** on claude.ai. Org sync reads the repository
through the Claude GitHub App and pushes the plugin to every member, so nothing
needs committing per repository and nothing needs MDM.

For a hard lock — nobody swaps in their own hooks — put this in
`managed-settings.json` (`/Library/Application Support/ClaudeCode/` on macOS,
`/etc/claude-code/` on Linux):

```json
{
  "extraKnownMarketplaces": {
    "plakar": { "source": { "source": "github", "repo": "PlakarKorp/claude-standards" } }
  },
  "enabledPlugins": { "plakar-standards@plakar": true },
  "allowManagedHooksOnly": true,
  "strictKnownMarketplaces": [
    { "source": "github", "repo": "PlakarKorp/claude-standards" },
    { "source": "github", "repo": "anthropics/claude-plugins-official" }
  ],
  "disableSideloadFlags": true
}
```

## Changing the rules

Keep `rules/` tight. Claude Code caps hook output at 10,000 characters, and
long instruction sets measurably reduce how well they are followed. A rule earns
its place if a reviewer has had to say it twice.

- A rule a tool can check → `.golangci.yml` in the target repo.
- A rule about *how* to do a multi-step job → a skill, not a rule file.
- A rule that must never be violated → a hook in `scripts/`.
- Everything else → `rules/`.

Test a hook before pushing:

```
make check                    # shellcheck + payload smoke tests
```

The plugin sets no `version`, so every commit on `main` is an update. A
developer gets it when the marketplace refreshes: on its own where auto-update
is on for it, otherwise with

```
claude plugin marketplace update plakar
claude plugin update plakar-standards@plakar
```

and it loads in the sessions started after that.
