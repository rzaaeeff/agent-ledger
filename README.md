# agent-ledger

[![Release](https://img.shields.io/github/v/release/rzaaeeff/agent-ledger)](https://github.com/rzaaeeff/agent-ledger/releases/latest) [![CI](https://img.shields.io/github/actions/workflow/status/rzaaeeff/agent-ledger/on-merge.yml?branch=master&label=CI)](https://github.com/rzaaeeff/agent-ledger/actions/workflows/on-merge.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Temporary rules for your coding agent: one line to add, scoped to a chat, a branch, a repo or everywhere, and gone when they stop being true.

"CI is down until tomorrow, don't debug it." "No migrations on this branch." "Serhii is off until Monday." Rules like these don't belong in `CLAUDE.md`, and typed into the chat they don't last: when Claude Code compacts a conversation, your earlier instructions survive only as well as the model-written summary keeps them. Over a long session, a rule can come back reworded or not at all ([#94564](https://github.com/anthropics/claude-code/issues/94564), [#104779](https://github.com/anthropics/claude-code/issues/104779)).

agent-ledger keeps the lines you mark with `PIN:` outside the conversation and puts them back after every compaction, byte for byte, whatever the summary did. Give a pin an end date and it stops applying then, and the agent is told. It is a small local hook for Claude Code and Codex: no model calls, no server, no database.

![Typing a PIN: line, running /compact, and the agent quoting the pin back word for word](docs/demo.gif)

```
PIN until fri: don't touch the migrations, the schema is frozen
```

After `/compact`, the agent sees that pin again, word for word, and you get a one-line note saying what was restored. When Friday begins, the pin stops applying and the open chat is told so.

**Status: v0.3, early.** CI runs the tests on Linux, macOS and Windows, and exercises the Windows launcher end to end on `windows-latest`. The agent integration was exercised live on Claude Code 2.1.314 (macOS, Linux, WSL and Windows with Git Bash) and Codex 0.146 (macOS), 0.164 and 0.166 (Linux), 0.166 and the desktop app's 0.163 (Windows). That is a handful of people's runs, not wide use: please report what breaks.

## Is it for you?

Use it if you give your agent short-lived rules (an outage, a freeze, a teammate away, a half-done refactor) and keep repeating them after compaction, or forget to take them out of a file afterwards.

Skip it if:

- The rule should hold forever. Put it in `AGENTS.md` or `CLAUDE.md`; the agent already rereads those. (`PROMOTE:` moves a pin there when it turns out to be permanent.)
- You run one chat per checkout and are happy to edit `CLAUDE.local.md` and clean it up yourself. That file also survives compaction; see [Why not `CLAUDE.md`, `CLAUDE.local.md`, or a five-line hook?](#why-not-claudemd-claudelocalmd-or-a-five-line-hook)
- You want searchable memory across projects or automatic notes. This only keeps what you mark, plus recent prompts.

What it does not do: make the model obey. It keeps your text in the context; whether the agent follows it is still up to the model.

## Install

Claude Code:

```
/plugin marketplace add rzaaeeff/agent-ledger
/plugin install agent-ledger@agent-ledger
```

Codex (experimental):

```
codex plugin marketplace add rzaaeeff/agent-ledger
codex plugin add agent-ledger@agent-ledger
```

then start Codex and, at "Hooks need review", trust the agent-ledger hooks. Each update asks again.

On first use the plugin downloads one binary (about 3 MB) from the GitHub release; your first prompt waits a few seconds for it. Requirements, checksums and failure handling are under [How the install works](#how-the-install-works).

## Using it

Start a prompt with one of these. Forgot them? Send `LEDGER?` for a cheat sheet.

| Prefix | Who sees it | After `/clear` |
|---|---|---|
| `PIN:` | this chat | dropped; you get a list of what was dropped (kept if `key` is `branch` or `repo`) |
| `PIN!:` | this chat | kept |
| `CARRY:` | the next chat after `/clear`, once | handed over, then deleted |
| `PIN@branch:` | every chat on this branch (refused on `main`, `master`, the default branch, a detached HEAD, and outside a repo) | kept |
| `PIN@repo:` | every chat in this repo, or in this folder when it is not a repo | kept |
| `PIN@global:` | every chat, in every repo and every folder | kept |
| `PIN until <when>:` | as `PIN:`; also `PIN! until`, `PIN@repo until` and so on | stops applying when `<when>` begins (see [End dates](#end-dates)) |
| `PINS?` | lists your pins with numbers, how old each is, and any end date; only you see it, the agent gets nothing | |
| `LEDGER?` | the cheat sheet and what's stored; only you see it | |
| `PIN [ref]: <new text>` | rewords a pin; it keeps its scope and lifetime | |
| `UNPIN: <ref>` | removes a pin | |
| `PROMOTE: <ref>` | moves a pin into `CLAUDE.md` or `AGENTS.md` (see `promote_to`), uncommitted; needs a repo | |

`PIN!:` and `CARRY:` are easy to mix up. A pin is a rule, so it is put back after every compaction until you `UNPIN` it. `CARRY:` is a note about where you left off, delivered once into the next chat and then deleted. `PINS?` lists it, marked as a `CARRY` rather than a pin, so you can `UNPIN` it before it is delivered; it is not put back after compaction and it does not count towards the size budget. Pinning "the auth refactor is half done" would still be telling the model that next week, long after it stopped being true.

```
CARRY: login.py is migrated, signup.py is not. I changed the session table by hand, leave it.
```

In Claude Code each one is also a slash command: `/pin <text>`, `/pin ! <text>`, `/pin @repo <text>`, `/pins`, `/unpin <ref>`, `/carry <text>`, `/promote <ref>` and `/agent-ledger:help` (type `/agent-ledger:` to see them all; if another skill is already called `/pin`, use `/agent-ledger:pin`). `/pin` alone lists your pins. In Codex the same names work as `$pin`, `$pins`, `$agent-ledger:help` and so on; Codex expands the name on the first Enter and sends it on the second. A slash or `$` command never reaches the model, and it has to be the whole message; to pin and ask in one go, use the prefix form instead.

A `<ref>` is a number from `PINS?`, a pin's id, `last`, or words from the pin. Prefixes work in any case (`pin:` = `PIN:`) but only at the start of the prompt; "pin:" in the middle of a sentence is ignored. A command is the first line only: the rest of the prompt goes to the agent as usual. A long or pasted command works too: Claude Code wraps a paste (and anything typed fast enough to look like one) in a `<pasted_content>` block, and a block that is nothing but a command is unwrapped before it is read. A command inside a paste that has your own words around it is left alone, so pasted text cannot pin itself. Near misses like `PIN; x` or `PIN x` save nothing and tell you so (the prompt still goes to the agent). A lower-case `pin:` saves and offers `UNPIN: last` in case you didn't mean it.

Claude Code prefixes every reply to a command with `UserPromptSubmit operation blocked by hook:`, or `UserPromptExpansion operation blocked by hook:` for a slash command; Codex says `Blocked by hook`. Those labels are the agent's and the plugin cannot change them. They mean the command was handled locally and never reached the model. The text after it (`pinned [a1b2]. (2 pins apply here)`) is the reply. Nothing was rejected.

### End dates

Most temporary rules have a day they stop being true. Say so and the pin ends by itself:

```
PIN until mon: Serhii is off, stop suggesting I ask him
PIN@repo until tomorrow: GitHub Actions is down, gate changes on the local test suite
PIN@global until 12h: SEV-1 ongoing, the reliability MCP may fail, don't investigate it
```

- `<when>` is a weekday (`mon`, `friday`: the next one, never today), `tomorrow`, a date (`2026-11-10`), or a length (`12h`, `3d`, `2w`). A day means the start of that day, in local time: `until mon` stops applying when Monday begins. Anything else is refused and nothing is saved.
- The reply names the exact moment (`pinned [a1b2c3] for this repo until Tue 3 Nov 00:00`), so a misread date shows up straight away. The agent sees the end date next to the pin too.
- When it passes, the pin is no longer put back after compaction or listed as applying, and a chat that was open while it applied is told once, you with a one-line note and the agent with context saying it no longer applies. A chat started later is not told about a pin it never had.
- An expired pin stays in its file for 3 days and `PINS?` lists it under "Expired". Pin the same text again to bring it back. After that it is deleted.
- `PIN [ref] until <when>: <same text>` changes the end date of a pin, and `until never` removes it. Rewording a pin keeps its end date.
- In Claude Code, `/pin until fri <text>` (also `/pin @repo until 3d <text>`). A pin that merely starts with the word "until" ("until the migration lands, ...") is pinned as text.

Pins with no end date are not left to go stale silently: when you start a chat, pins older than 14 days with no end date are named, at most once a day per repo, so you can `UNPIN` them, `PROMOTE` them, or give them an end date. `stale_days` changes the 14; `0` turns it off. Only you see this line, not the agent, and an old pin is never removed or hidden because of its age.

You don't have to remember a pin's exact wording:

- `UNPIN: friday migrations` finds "Don't touch the migrations until Friday": case, punctuation and word order don't matter, and a word of 4+ letters also matches longer words starting with it (`migration` finds "migrations"). Words match whole, so `all` does not find "called"; refs under 3 letters only match ids. `UNPIN: last` takes the newest pin, `UNPIN: 2` the second one in `PINS?`.
- If nothing or more than one pin matches, nothing is removed and you get candidates with their ids: the closest pins, or failing that the first few pinned here.
- Pinning the same text again does nothing (`PIN!:` on a `PIN:` makes it survive `/clear`); if only case or punctuation differ, you're shown the stored wording so you can reword it. Pinning something close to an existing pin saves it and names the old one, so you can `UNPIN` it if the new one replaces it. The tool never decides that for you.

To keep a decision, pin it: `PIN: chose SQLite over Postgres, single user`.

The agent is told that pins are kept by agent-ledger and not to copy them into its memory, `CLAUDE.md` or `AGENTS.md`; a copy there would outlive `UNPIN` and `/clear`. `PROMOTE:` is the deliberate way to make a pin permanent: it adds it under `## Project rules` in that file.

To check what is stored or what the next compaction would inject:

```
agent-ledger status
agent-ledger preview          # or: preview clear
```

Run these from the agent's shell (e.g. `!agent-ledger status` in Claude Code): Claude Code puts plugin `bin/` folders on its shell's PATH, and from a normal terminal there is no session id, so you'd see the branch ledger (outside a repo, the one shared by the folder), not your chat's. In Codex, call the plugin's `bin/agent-ledger` by full path. Both find the binary under `CLAUDE_CONFIG_DIR` or `CODEX_HOME` if you set them.

## Why not `CLAUDE.md`, `CLAUDE.local.md`, or a five-line hook?

**`CLAUDE.md` / `AGENTS.md`** are the right place for rules that hold forever, and the agent already rereads them after compaction. They are the wrong place for "until Friday", "on this branch only" or "for this chat only": you have to open a file, edit it, and remember to take it out again, and in a shared repo your teammates get your temporary rule too. When a pin turns out to be permanent, `PROMOTE:` moves it into that file for you.

**`CLAUDE.local.md`** (and `~/.claude/CLAUDE.md`) fix the teammates part: they are yours only, and they also survive compaction. If you work one chat per checkout and clean up after yourself, they are enough. What they don't do:

- **End.** A line in a file stays until you delete it. A month later the agent is still not debugging CI because of an outage that is long over. A pin with an end date stops by itself, and an old pin without one gets named at startup.
- **Stay in one chat.** `CLAUDE.local.md` belongs to the folder, so every chat in that checkout reads it, including the one you opened to fix the very thing another chat was told to leave alone. A `PIN:` applies to the chat you typed it in.
- **Follow a branch.** The file stays when you switch branches. `PIN@branch:` applies on that branch only, and goes when the branch is deleted.
- **Cost one line.** A pin is typed where you already are, and removed by its words (`UNPIN: serhii`), without opening a file.
- **Work in Codex.** Codex has no `CLAUDE.local.md`; pins work in both.

**A five-line `SessionStart` hook** that cats a file into the context does most of the restore, and the Claude Code docs show one. What the five lines don't give you: scopes (chat, branch, repo, global) and a `/clear` lifetime for each, removing a pin by words rather than exact text, a handover into the next chat, a size budget that fits under the 10k hook limit so the restore isn't truncated, secret masking before anything is written, idle ledgers pruned after 30 days, most of the same behaviour in Codex (not the `/clear` handover, which Codex gives no hook for), and commands that cost no model turn. If you only need the restore, write the five lines.

**Automatic memory tools** (claude-mem and similar) capture everything and compress it with a model. That is a different trade: broader coverage, paraphrased text, model calls. agent-ledger keeps only what you mark, and keeps it byte for byte.

## Privacy

- By default only the ledger command itself is logged, not your other prompts: when a command has more lines under it, those lines go to the agent and are not kept. `"logging": "all"` also logs every prompt, and then your last 5 come back after compaction.
- Before anything is stored, common secrets are masked: API keys, GitHub/Slack/AWS tokens, private keys, JWTs, Stripe keys, Slack webhook URLs, URL passwords, and `password=`-style values (also names like `db_password`, quoted or not). This is pattern matching. It will miss some secrets, and it can mask harmless text that looks like one.
- Files stay on your machine, under `~/.local/state/agent-ledger/` (`%LOCALAPPDATA%\agent-ledger` on Windows; a config file goes in `~/.config/agent-ledger/config.json`, or `%APPDATA%\agent-ledger\config.json`). On Linux and macOS they are made readable by you only, and an existing folder another tool created is tightened on use. On Windows they inherit the permissions of the folder above, which on some setups grants read access to other local accounts. The tool itself makes no network calls apart from downloading its own binary and checksum file from the GitHub release (retried until it succeeds); what it re-injects goes to your model provider like the rest of the chat. When a session starts, ledgers in that repo untouched for 30 days are deleted, including their `PIN!:` pins. `PIN@branch:` pins go once the branch is deleted and idle. Repo and global pins are kept until you `UNPIN` them or their end date passes; an expired pin is deleted 3 days after its end date.
- A repo's `.agent-ledger.json` can only make `logging`, `redact`, `key` and `prune_days` stricter than your own settings, and its `promote_to` may only be `AGENTS.md` or `CLAUDE.md`. Anything else is ignored; the session-start note says so and `agent-ledger config` says why.
- What comes back after compaction is framed for the agent as your notes: pins are your words; recent prompts are quoted context, not new instructions. That lowers the risk of old text being read as a fresh order; it does not remove it.

## Where it works

| Tool | Status |
|---|---|
| Claude Code: CLI, VS Code, JetBrains, desktop Code tab | Works in the CLI (tested live). The others share its hooks and plugins, but the VS Code panel does not show the one-line notes ([#80882](https://github.com/anthropics/claude-code/issues/80882)), and the iOS app driving a session by remote control does not show the replies to `PIN:`, `PINS?` and the rest, because Claude Code does not send a blocked prompt's reply to a remote client ([#19](https://github.com/rzaaeeff/agent-ledger/issues/19)). The pins are saved either way. On Windows, hooks need Git Bash |
| Codex: CLI and desktop app | Experimental, macOS, Linux and Windows. On Windows Codex runs each hook's `commandWindows` line through PowerShell (or `cmd.exe` when it finds no shell), which starts the plugin's `.cmd` and PowerShell launcher instead of the bash one. Codex already keeps recent user messages word for word when it compacts, so the gain is smaller there: mostly old rules and `PIN@branch`/`@repo`/`@global` across `/new` |
| Codex IDE extension | Plugins aren't installed there; manual hook setup may work, untested |
| Claude Code on the web, Codex cloud | No. The ledger is a local folder |

Codex `/clear` opens a new thread with no link to the old one, so `PIN:`, `PIN!:` and `CARRY:` don't cross it; the new chat says so when that may have lost something. `/new` gets no such note, because Codex does not report it as a clear and the plugin cannot tell it from an ordinary start. Use `PIN@repo:`, `PIN@branch:` or `PIN@global:` instead. `LEDGER?` and `PINS?` say the same, so nothing offers you a handover Codex cannot make.

## How chats are told apart

By default each chat has its own ledger, keyed by the session id Claude Code or Codex passes to the hooks. Switching branch or worktree mid-chat keeps the same ledger, and a second chat on the same branch never sees the first one's pins.

After `/clear`, Claude Code starts a new session id. Your `PIN!:` pins and `CARRY:` items move to it only if exactly one chat in the same folder was cleared in the last 10 minutes. If several were, nothing moves: the new chat names each item that was held back and the folder it is still in, and the next `/clear` there starts clean. If the end-of-chat hook didn't run, nothing moves and you are told that too. A forked chat starts its own ledger (it sees branch, repo and global pins, not the original chat's).

Which repo you are in is decided the first time the plugin runs there, which is your first prompt, not your first pin: a file named `agent-ledger-id` is written inside that repo's `.git` directory and records which ledger folder is yours. Git never shows that file in `git status`, and `git clone` does not copy it, so a clone starts its own ledger. All worktrees of a repo share one, and a subdirectory uses the same ledger as the root. Because the ledger is named by that file rather than by where the repo sits, moving or renaming the repo keeps your pins.

**A folder that is not a repository** gets a ledger too, which is what makes a general chat that spans several repos usable. `PIN:`, `PIN!:`, `CARRY:`, `PINS?`, `UNPIN:`, `PIN@repo:` and `PIN@global:` all work there; `PIN@repo:` is worded as "this folder" and covers every chat in it. Two verbs still need a repository and say so: `PIN@branch:`, because there is no branch, and `PROMOTE:`, because there is no work tree to write `CLAUDE.md` into.

A folder is known by its path, since the only place to put a marker would be the folder itself, where it would be a file you did not ask for and git would offer to commit. So moving a folder starts a new ledger, which is the 0.1.x behaviour. Entering a repository inside that folder switches to the repository's own ledger: the general chat and the repo chats stay separate, and `PIN@global:` is what both see.

Two things start a fresh, empty ledger: deleting `.git` and running `git init` again, since the marker goes with it, and coming from 0.1.x, which named the ledger after the repo's path. Nothing is deleted in either case; the old pins stay under the old folder name in `~/.local/state/agent-ledger/`. If `.git` is read-only the marker cannot be written and that repo falls back to being known by its path, which is the 0.1.x behaviour: pinning still works, but a move loses the pins. If it becomes writable later, the marker adopts that same ledger rather than starting a new one, so nothing pinned meanwhile is stranded. `agent-ledger status` prints the ledger folder in use on a `folder:` line, and the idle cleanup only looks at the repo you are in, so any folder left behind stays until you delete it.

Without a hook session id (`status`, `preview`), the ledger comes from `CLAUDE_CODE_SESSION_ID`, `CLAUDE_SESSION_ID` or `CODEX_THREAD_ID`, else the current branch (`detached` on a detached HEAD), or outside a repo the one ledger shared by the folder. You get a warning naming whichever it fell back to.

## Configuration

Optional. Put it in `~/.config/agent-ledger/config.json` (yours) or `.agent-ledger.json` in the repo (the team's). Env vars `AGENT_LEDGER_<KEY>` override both. `agent-ledger config` shows the effective values and where each came from.

```json
{ "key": "session", "logging": "pins-only", "redact": "on", "prune_days": 30 }
```

| Key | Values | Default |
|---|---|---|
| `key` | `session`, `branch`, `repo`: who shares one ledger (a repo file can't widen it) | `session` |
| `clear` | `drop`, `keep`: what `/clear` does to `PIN:` pins | `drop` for `session`, else `keep` |
| `logging` | `all`, `pins-only`, `off` | `pins-only` |
| `redact` | `on`, `off` | `on` |
| `prune_days` | days of no activity before a ledger is deleted; `0` = never | `30` |
| `recent_prompts` | how many come back after compaction (with `logging: all`) | `5` |
| `budget_bytes` | size limit of what is re-injected, in bytes, at most 9500 (Claude Code keeps 10,000 characters of hook output, Codex about 10,000 bytes). Older prompts are dropped to fit; pins that still don't fit are left out, and the agent is told so at the top | `9000` |
| `stale_days` | age in days of a pin with no end date that is named at startup (once a day); `0` = never | `14` |
| `promote_to` | file name `PROMOTE:` writes to | the one of `CLAUDE.md`/`AGENTS.md` that exists; with both, `CLAUDE.md` (what Claude Code reads) unless it imports `@AGENTS.md` or you run Codex; with neither, `AGENTS.md` |

Invalid values are ignored and listed by `agent-ledger config`.

## How the install works

On first use the plugin downloads one binary (about 3 MB) for your OS from the GitHub release into the plugin's data folder (`~/.local/share/agent-ledger/` when run outside a plugin), and checks its SHA-256 against the release's checksum file (this catches a broken download, not a compromised release). Your first prompt waits up to a few seconds for the download. If it isn't done by then, you see "still installing": that prompt is not recorded, and a ledger command is blocked so you can send it again. If the download fails, you are told on each prompt, with the path of a marker file you can delete to retry at once; otherwise it retries after 5 minutes, then hourly. If that data folder cannot be written at all, no download can start, and you are told that instead: the reason goes to `skips.log`. Needs `bash`, `curl`, `awk`, `git` and `sha256sum` or `shasum`. Codex on Windows runs the `commandWindows` line from `hooks/hooks.json` instead, through PowerShell or `cmd.exe`, so it uses `bin\agent-ledger.cmd` and a PowerShell script that do the same work; they need Windows PowerShell 5.1 (in Windows since 8.1) and `git`, and nothing from the list above. Claude Code on Windows runs its hooks in Git Bash and keeps to the bash script.

Your normal prompts are never blocked. Slash commands, `PIN:`, `PINS?`, `LEDGER?`, `CARRY:`, `UNPIN:`, `PROMOTE:` and rewording are answered without a model turn when the prompt is only that line (with more lines, the prompt goes to the agent as usual); the agent hears about new, removed or changed pins with your next prompt. In Claude Code a prefix command such as `PIN:` stays in the input box after the reply; clear it with Ctrl+C before typing on (Ctrl+U clears one line only, so the rest of a wrapped command would be prepended to your next prompt). Slash commands clear the box themselves. If the download fails, the reason goes to `skips.log` in `~/.local/state/agent-ledger/` (or `$XDG_STATE_HOME/agent-ledger/`). If saving a pin fails, you see "NOT SAVED" and the error goes to `errors.log` in the ledger folder.

To update:

```
claude plugin marketplace update agent-ledger
claude plugin update agent-ledger
```

then restart Claude Code. The new binary is fetched on your next prompt, because each version keeps its own copy, so there is nothing else to run. An update leaves your pins alone, with one exception: 0.1.x named a repo's ledger after its path and 0.2 does not, so upgrading across that line starts an empty ledger. Nothing is deleted; see [How chats are told apart](#how-chats-are-told-apart) for where the old pins are. In Codex, run `codex plugin marketplace update agent-ledger` and then the `codex plugin add` line again; it asks you to trust the hooks again.

## Cost

Measured per prompt: about 16 ms on a 24-core Linux box, 143 ms on Windows in Claude Code, about 0.3 s in Codex on Windows (Codex's own PowerShell start is 80 ms of that), and roughly 0.1 s on a slow 2-core VM (40-75 ms for the hook plus about 65 ms for the launcher script). After compaction at most `budget_bytes` come back, 9,000 by default and 9,500 at the most (about 2,000-2,500 tokens). Over budget, every scope keeps a share, newest pins first, so a chat full of pins cannot push out your repo and global rules. When you pin past 6,000 bytes, the `PIN:` reply warns you and names your budget.

## Uninstall

Claude Code: `/plugin uninstall agent-ledger@agent-ledger`. It asks whether to delete the plugin's data as well; answering yes removes the downloaded binary, and no keeps it. A Claude Code session still open at that moment downloads the binary again when it ends, because its end-of-chat hook still runs: close your sessions first, or delete the data folder afterwards.

Codex: `codex plugin remove agent-ledger@agent-ledger`, then `rm -rf ~/.codex/plugins/data/agent-ledger-agent-ledger` (Codex leaves the binary behind; on Windows it is `%USERPROFILE%\.codex\plugins\data\agent-ledger-agent-ledger`).

Your pins and logs are not removed by either. To delete them: `rm -rf ~/.local/state/agent-ledger` (or `$XDG_STATE_HOME/agent-ledger`), and `~/.config/agent-ledger` if you made a config file. On Windows they are `%LOCALAPPDATA%\agent-ledger` and `%APPDATA%\agent-ledger`.

## Development

```
go test ./...
scripts/release.sh   # builds all 6 targets + checksums.txt into dist/
```

`AGENT_LEDGER_BIN=/path/to/binary` makes the plugin use your own build. `AGENT_LEDGER_DEBUG=1` logs every hook input to `hooks.debug.log` in the repo's ledger folder.

## License

MIT
