# Local Setup Guide

A tested, step-by-step setup for claude-mem on your own machine, using your
**Claude subscription** as the compression provider.

Every command below was executed and verified end-to-end (install → worker →
observation compressed by the model → stored → retrieved via search) before
being written down. Where a step produced a warning, the warning is reproduced
verbatim so you know it is expected.

---

## 1. What you are installing

claude-mem is a Claude Code **plugin**, not a library you import. It does not
run out of this repository. Installing it writes to your home directory:

| Path | Contents |
|---|---|
| `~/.claude/plugins/marketplaces/thedotmack/` | The plugin itself + its `node_modules` |
| `~/.claude/plugins/cache/thedotmack/claude-mem/<version>/` | Versioned plugin cache |
| `~/.claude-mem/settings.json` | Provider / runtime configuration |
| `~/.claude-mem/claude-mem.db` | SQLite memory store (28 tables, FTS5 indexes) |
| `~/.claude-mem/logs/` | Daily worker logs |
| `~/.claude/plugins/known_marketplaces.json` | Marketplace registration |
| `~/.claude/plugins/installed_plugins.json` | Plugin registration |

A background **worker** listens on `127.0.0.1:37700`. Claude Code hooks
(`SessionStart`, `UserPromptSubmit`, `PostToolUse`, and others) push tool-use
events to it; the worker asks a model to compress them into observations and
writes those to SQLite. Future sessions get relevant observations injected back.

> Nothing is stored in this repo, and nothing leaves your machine except the
> compression calls to the model provider.

---

## 2. Prerequisites

| Requirement | Minimum | Check |
|---|---|---|
| Node.js | ≥ 20.12.0 | `node -v` |
| Bun | ≥ 1.0 | `bun --version` |
| uv | any | `uv --version` |
| Claude Code | current | `claude --version` |

Bun and uv are auto-installed by the installer if missing. SQLite is bundled.

**Windows:** if you get `npm : The term 'npm' is not recognized`, install
Node.js from <https://nodejs.org> and restart your terminal so `PATH` picks it up.

---

## 3. Install

Run this in a **real terminal**, not through a script runner. The installer is
an interactive TUI and behaves differently without a TTY (see §6).

```bash
npx claude-mem install
```

Answer the prompts:

- **IDE** → `claude-code`
- **Runtime** → `worker` (the default; `server` brings up Docker with Postgres + Redis)
- **Provider** → `claude`, then choose the **subscription / logged-in account**
  option rather than pasting an API key

### Non-interactive equivalent

If you would rather not sit through the prompts, this is the exact flag set
that was verified:

```bash
npx claude-mem install --ide claude-code --provider claude --runtime worker
```

Non-interactively the installer skips the API-key prompt and records your
existing Claude login. Confirm the result:

```bash
cat ~/.claude-mem/settings.json
```

Expected:

```json
{
  "CLAUDE_MEM_RUNTIME": "worker",
  "CLAUDE_MEM_PROVIDER": "claude",
  "CLAUDE_MEM_CLAUDE_AUTH_METHOD": "subscription"
}
```

### Expected warning during install

```
[marketplace-npm-install] tree-sitter peer-dep ERESOLVE was resolved with the
--legacy-peer-deps fallback. Benign for the marketplace install; re-evaluate
when tree-sitter peer ranges change.
```

This is expected and self-recovering. The tree-sitter grammar packages declare
mutually incompatible `tree-sitter` peer ranges (`^0.21`, `^0.21.1`, `^0.22.4`);
the installer retries with `--legacy-peer-deps` and proceeds. The install is
not broken by it.

---

## 4. Start the worker

Interactive installs offer to auto-start. Non-interactive ones print
`Worker autostart skipped`. Either way:

```bash
npx claude-mem start
npx claude-mem status
```

Expected:

```
Worker is running
  PID: <pid>
  Port: 37700
  Version: 13.15.2
  Worker path: ~/.claude/plugins/marketplaces/thedotmack/plugin/scripts/worker-service.cjs
```

You do not normally need to run `start` by hand again — the `SessionStart` hook
starts the worker whenever Claude Code launches.

---

## 5. Verify it actually works

Three levels of verification, cheapest first.

### 5a. Health check

```bash
npx claude-mem doctor
```

All five checks should pass:

```
✓ Bun runtime            v1.3.11
✓ uv (vector search)     uv 0.8.17
✓ Plugin installed       ~/.claude/plugins/marketplaces/thedotmack
✓ Marketplace runtime    node_modules and install marker present
✓ Worker daemon          healthy at http://127.0.0.1:37700

All required checks passed.
```

Direct HTTP check:

```bash
curl -s http://127.0.0.1:37700/health
# {"status":"ok","timestamp":...,"activeSessions":0}
```

### 5b. Database initialized

```bash
ls -la ~/.claude-mem/claude-mem.db
```

The schema (28 tables including `observations`, `session_summaries`,
`user_prompts`, and their FTS5 shadow tables) is created on first worker boot.
Confirm in the log:

```bash
grep "FTS5 tables created successfully" ~/.claude-mem/logs/claude-mem-$(date +%Y-%m-%d).log
```

### 5c. Real end-to-end test

This is the one that matters — it proves the model can actually be reached and
that compression writes to disk.

1. Open Claude Code in any project and do a few substantive things (edit a
   file, run a command). Trivial single file-reads are deliberately *not*
   recorded — the model replies "No observations to record at this time."
2. Watch the pipeline:

```bash
tail -f ~/.claude-mem/logs/claude-mem-$(date +%Y-%m-%d).log
```

You want to see this sequence:

```
[HOOK  ] → PostToolUse: Edit(...)
[QUEUE ] ENQUEUED | type=observation | depth=1
[SDK   ] Starting SDK query {authMethod=Claude Code OAuth token ...}
[SDK   ] ← Response received (1167 chars) <observation>
[DB    ] STORED | obsCount=1 | obsIds=[1]
```

`STORED` is the success signal.

3. Confirm it is searchable:

```bash
npx claude-mem search "port configuration"
```

A stored observation looks like this (fields abbreviated):

```
type:      change
title:     PORT configuration externalized to environment variable
facts:     ["PORT constant changed from hardcoded 37700 to ...", ...]
generated_by_model: claude-haiku-4-5-20251001
```

Note the compression model is Haiku — cheap and fast — regardless of which
model you use interactively.

**Memory injection begins on your second session in a given project.** The
first session only records. If nothing appears in session one, that is correct
behavior, not a fault.

---

## 6. Gotchas worth knowing

### Auto-update points at upstream, not your fork

After install, `~/.claude/plugins/known_marketplaces.json` contains:

```json
{
  "thedotmack": {
    "source": { "source": "github", "repo": "thedotmack/claude-mem" },
    "autoUpdate": true
  }
}
```

If you are running a **fork** and intend your own changes to survive, this
matters: auto-update pulls from `thedotmack/claude-mem` and will replace the
installed plugin with upstream's build.

**This is not hypothetical — it was observed during validation.** A fork built
and installed at 13.15.2 was silently replaced by upstream 13.15.3 roughly four
minutes later, with no prompt and no restart:

```jsonc
// ~/.claude/plugins/installed_plugins.json, minutes after installing 13.15.2
{
  "installPath": ".../cache/thedotmack/claude-mem/13.15.3",
  "version":     "13.15.3",
  "installedAt": "2026-08-24T11:24:52.750Z",   // our fork build
  "lastUpdated": "2026-08-24T11:28:57.442Z",   // upstream overwrote it
  "gitCommitSha": "e2d1df569a8f04075d40e92461128ece7cf04c82"
}
```

The running worker reported `Version: 13.15.3` under a new PID. Both versions
remain in `~/.claude/plugins/cache/thedotmack/claude-mem/`, but the *active* one
is upstream's. Two options:

- **Keep upstream and treat the fork as source-only** — leave it alone. This is
  right if you are not modifying plugin behavior.
- **Track your fork** — set `autoUpdate` to `false`, or point `repo` at your own
  fork and re-add the marketplace inside Claude Code:

  ```
  /plugin marketplace add <your-org>/claude-mem
  /plugin install claude-mem
  ```

  Your fork's `.claude-plugin/marketplace.json` already declares `"source":
  "./plugin"`, so the committed `plugin/` directory is what gets installed.

### The installer needs a TTY for the good path

`process.stdin.isTTY` gates every prompt. Piping the installer, running it from
a CI step, or invoking it from a wrapper script silently skips the provider,
model, and Pro-trial prompts and falls back to defaults. Run it directly in a
terminal.

### Building from source regenerates committed bundles

`npm run build` rewrites `plugin/scripts/*.cjs` and `plugin/ui/viewer-bundle.js`.
Because the repo ships **no `package-lock.json`**, a fresh `npm install`
resolves different transitive dependency versions than whoever produced the
committed bundles, so these files show large diffs that are almost entirely
esbuild identifier-hash churn. Do not commit that churn unless you actually
changed the source it was built from.

If you do build locally, skip the native tree-sitter compilation — it is not
needed for the build and costs a lot of time and disk:

```bash
npm install --ignore-scripts
npm run build
```

### Uninstalling

Close **all** Claude Code sessions first. Active hooks will recreate
`~/.claude-mem` underneath you otherwise.

```bash
npx claude-mem uninstall
```

---

## 7. Configuration

Settings live in `~/.claude-mem/settings.json`.

### Mode and language

`CLAUDE_MEM_MODE` controls both workflow behavior and the language observations
are written in:

```json
{ "CLAUDE_MEM_MODE": "code--zh" }
```

The README only documents `code`, `code--zh`, and `code--ja`, but the shipped
plugin actually includes ~30 language variants following the pattern
`code--<ISO 639-1 code>` (`code--de`, `code--fr`, `code--ko`, `code--pt-br`, …)
plus several non-language workflow modes: `code--chill`, `email-investigation`,
`law-study`, `law-study--chill`, and `meme-tokens`.

List what is actually installed rather than trusting the README:

```bash
ls ~/.claude/plugins/marketplaces/thedotmack/plugin/modes/
```

Restart Claude Code after changing the mode.

### Other useful knobs

| Setting | Effect |
|---|---|
| `CLAUDE_MEM_PROVIDER` | `claude` \| `gemini` \| `openrouter` |
| `CLAUDE_MEM_CLAUDE_AUTH_METHOD` | `subscription` \| `api-key` \| `gateway` |
| `CLAUDE_MEM_RUNTIME` | `worker` (local) \| `server-beta` (Docker pg + redis) |
| `CLAUDE_MEM_WELCOME_HINT_ENABLED` | `false` silences the first-session hint |

Full reference: <https://docs.claude-mem.ai/configuration>

---

## 8. Day-to-day commands

```bash
npx claude-mem status              # is the worker up?
npx claude-mem doctor              # diagnose install + runtime health
npx claude-mem restart             # after changing settings
npx claude-mem search "<query>"    # query stored memory
npx claude-mem stop                # stop the worker
npx claude-mem update              # update to latest published version
```

Logs:

```bash
tail -f ~/.claude-mem/logs/claude-mem-$(date +%Y-%m-%d).log
```

Optional: open <http://127.0.0.1:37700> in a browser while working to watch
observations stream in live.

To front-load memory for a project instead of building it up passively, run
`/learn-codebase` inside Claude Code (takes a few minutes).

---

## 9. If something is wrong

Start with `npx claude-mem doctor` — it checks Bun, uv, plugin installation,
marketplace `node_modules`, and worker health, and names what is broken.

> The upstream README says a `troubleshoot` skill auto-diagnoses problems. As of
> v13.15.2 no such skill ships in `plugin/skills/`. The skills that do ship are:
> `babysit`, `cloud-sync`, `design-is`, `do`, `how-it-works`, `knowledge-agent`,
> `learn-codebase`, `make-plan`, `mem-search`, `mode-creator`, `oh-my-issues`,
> `pathfinder`, `smart-explore`, `standup`, `timeline-report`, `version-bump`,
> `weekly-digests`, `what-the`, `wowerpoint`.

Repair a broken runtime (re-runs Bun/uv setup and reinstalls the marketplace
dependencies) without touching your stored memory:

```bash
npx claude-mem repair
```

Generate a full bug report:

```bash
cd ~/.claude/plugins/marketplaces/thedotmack && npm run bug-report
```

- Troubleshooting guide: <https://docs.claude-mem.ai/troubleshooting>
- Issues: <https://github.com/thedotmack/claude-mem/issues>
