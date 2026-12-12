# Brain by AIVM — Claude Code plugin

Governed, verifiable memory for your AI agents. Install it once and every session
automatically recalls what your company knows and syncs what you learn back — with a
tamper-evident record of every access, scoped to what your identity is cleared to see.

## Install

```
claude plugin marketplace add Hey-Brain/heybrain-claude-plugin
claude plugin install brain-memory@aivm
```

> **Already installed from `AIVMNetwork/aivm-integrations`?** This repo moved to
> `Hey-Brain/heybrain-claude-plugin`. The old address still redirects for now, but re-add the
> marketplace so updates keep working:
>
> ```
> claude plugin marketplace remove aivm
> claude plugin marketplace add Hey-Brain/heybrain-claude-plugin
> ```
>
> The plugin name (`brain-memory@aivm`) and your credentials are unchanged.

Then set your credentials (get them from **heybrain.io → Connect Claude Code**):

```
export AIVM_BRAIN_URL="https://api.heybrain.io"
export AIVM_AGENT_KEY="ak_..."     # your one-time agent key
```

Restart Claude Code (plugins + MCP load at startup). That's it.

## What it does — automatically

| Lifecycle | Hook | Effect |
|---|---|---|
| Session start | `SessionStart` | Loads your governed company context into the session. |
| Each prompt | `UserPromptSubmit` | Injects ACL-filtered recall relevant to what you're asking. |
| Before compaction | `PreCompact` | Emits a memory anchor so context survives compaction. |
| Session end | `SessionEnd` | Syncs the salient turns into governed memory (in the background). |

Every capture is attributed to your agent identity and hash-chained in the ledger.

## Shared memory is not instructions

Shared memory can contain text written by other people and tools. Each recalled line starts with
`| ` so Claude can tell it apart from your own messages. That lowers the risk that text in memory
makes Claude do something you didn't ask for. It doesn't remove it. Claude Code's permission
prompts are what stop an action, so if you turn them off you carry more of that risk.

## Skills

- **brain-memory** — recall discipline: search before answering, cite sources, respect withholding.
- **brain-document** — capture decisions/lessons/fixes the moment they happen.
- **brain-wrap** — consolidate a session into durable memory before you exit.

## Commands

The brain-wrap **skill** auto-fires near session exit — no command needed. Manual utilities:

- `/brain-status` — what's in your brain + sync state.
- `/brain-push [folder]` — upload local notes/files into the governed brain (searchable immediately).

## Statusline

`statusline/aivm-statusline.sh` renders `● model · 🧠 brain (role) · topic · 5h/wk limits`
in Claude Code's statusline. Install it with `npx @heybrain/heybrain statusline install` — never
by a hook. If you already have a statusline, we **compose**: your line stays yours, the
brain segment is appended; the original is backed up and restored verbatim on uninstall.
Render is cached-only (background refresh) — an unreachable brain never slows your terminal.

## Windows

The hooks run in Git Bash.

- **Keep your home folder in the normal Windows user profile** (`C:\Users\you`). Windows keeps other
  accounts out of that folder. The hooks can't check permissions on Windows, so if your home folder is
  moved to a shared drive, your agent key and settings there aren't protected.
- **You need curl 8.3 or newer.** Check with `curl --version` in Git Bash. With an older version the
  hooks can't reach your brain.

## Why it's different

Unlike ungoverned memory plugins, every read and write is **permission-aware** (you only
see what you're cleared to), **content-blind auditable** (a tamper-evident ledger of every
access, never your content), and **agent-attributed** (each capture carries your agent's
identity). Bring your own model key — nothing you connect trains a model.

MIT licensed. The memory backend runs at your brain (`AIVM_BRAIN_URL`); the plugin is thin
wiring over the published `@heybrain/heybrain` MCP server.
