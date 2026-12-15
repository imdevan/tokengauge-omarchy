# TokenGauge for Omarchy

An [Omarchy](https://omarchy.org) bar widget that tracks AI token usage and plan
limits. It's the Linux version of the TokenGauge macOS menu bar app.

![TokenGauge badges in the Omarchy bar](images/bar-badges.png)

Each agent gets a badge with its session / weekly % used. Click for the details:

<img src="images/panel.png" alt="TokenGauge panel with limits, a 7-day chart and models for Claude Code and Codex" width="400">

- **Claude Code and Codex**: plan limits, plus token totals and a breakdown from
  their logs in `~/.claude/projects` and `~/.codex/sessions`
- **Antigravity CLI** (`agy`): token totals and a breakdown from its
  conversations in `~/.gemini/antigravity-cli`, plus quota used and reset time
  from `agy`
- **Every other agent Omarchy tracks**: Grok, Cursor, Copilot, Qwen, OpenCode and
  more appear on their own once you use them, from the same usage data as
  Omarchy's Agents widget
- **Anthropic / OpenAI API** (optional): org-wide usage through Admin API keys
  stored in your keyring

Claude Code, Codex and Antigravity only appear once their session folders exist,
so an agent you've never run on this machine stays out of the bar and the list.

Agents without plan limits show today's tokens on the bar, and only on days you
use them.

Badges use your theme's green and yellow, then turn red at `warnPercent`
(set `colors` to `false` for plain bar text):

![Badges turning red past the warning level](images/bar-warning.png)

## Install

You need `python3`. `secret-tool` is only needed for the optional Admin API keys.

```bash
omarchy plugin add https://github.com/HeyitsTayters/tokengauge-omarchy.git --enable
```

Update it with `omarchy plugin update dev.tayters.tokengauge`.

## Remove

```bash
omarchy plugin remove dev.tayters.tokengauge
rm -rf ~/.cache/tokengauge ~/.local/state/tokengauge
```

If you stored Admin API keys, clear them too:

```bash
secret-tool clear service dev.tokengauge.apikeys account anthropic-admin
secret-tool clear service dev.tokengauge.apikeys account openai-admin
```

## Use

- **Click** opens the panel, **right-click** refreshes
- Keyboard: ↑/↓ scroll, `r` refreshes, `a` opens the agent list

### Choosing agents

Open **Agents** at the top of the panel and click one to show or hide it. A
hidden agent is left out of the bar and the panel, and TokenGauge stops collecting
its usage. With more than one monitor, the other bars catch up at their next
refresh.

<img src="images/agents.png" alt="The agent list with Claude Code and Codex shown and OpenCode hidden" width="400">

Keybindings can drive it through the shell:

```bash
omarchy-shell dev.tayters.tokengauge toggle    # also: open, close
omarchy-shell dev.tayters.tokengauge refresh
omarchy-shell dev.tayters.tokengauge hide opencode    # also: show
omarchy-shell dev.tayters.tokengauge status    # the latest snapshot as JSON
```

`python3 tokengauge.py` prints a snapshot in the terminal.

## Settings

Add these to the widget's entry in `~/.config/omarchy/shell.json`. They apply on
save.

```json
{ "id": "dev.tayters.tokengauge", "display": "highest", "warnPercent": 90 }
```

| Setting | Default | Meaning |
|---|---|---|
| `display` | `"badges"` | `badges`, `highest` (highest limit %), `tokens` (tokens today) or `icon` |
| `warnPercent` | `80` | Turn red from this %. Yellow starts at 50% |
| `hideAtLimit` | `true` | Leave an agent off the bar while any of its limits is at 100%, such as `agy` once its quota is spent. It stays in the panel |
| `colors` | `true` | Color the bar's percents green, yellow and red. Off shows them in the bar's text color. The panel keeps its colors |
| `refreshSeconds` | `60` | How often to read the logs, at least 15 |
| `claude` | `true` | Track Claude Code |
| `codex` | `true` | Track Codex CLI |
| `omarchyAgents` | `true` | Use Omarchy's usage data (see below). Off shows only Claude Code and Codex |
| `antigravity` | `true` | Track Antigravity CLI |
| `accountLimits` | `true` | Show Claude and Antigravity plan limits (see below) |
| `blockBudget` | `0` | 5-hour token budget for % gauges when Claude limits are off |
| `weeklyBudget` | `0` | Rolling 7-day token budget, likewise |
| `anthropicApi` | `false` | Show Anthropic org usage |
| `openaiApi` | `false` | Show OpenAI org usage |
| `icons` | `{}` | Text glyphs by agent id, replacing the drawn marks (see below) |

Claude Code, Codex and Antigravity token counts exclude cache reads, except in the breakdown.
Other agents report one total that includes them, so they have no breakdown and
can look larger.

### Display modes

| `display` | Shows |
|---|---|
| `badges` | ![Per-tool badges](images/bar-badges.png) |
| `highest` | ![Highest limit percent](images/bar-highest.png) |
| `tokens` | ![Tokens used today](images/bar-tokens.png) |
| `icon` | ![Icon only](images/bar-icon.png) |

### Icons

Claude and Codex get drawn marks, Antigravity gets the Nerd Font dinosaur
(`󱍢`, U+F1362), and other agents get their initial in a ring. Give any agent a
text glyph instead with `icons`, keyed by agent id:

```json
{ "id": "dev.tayters.tokengauge", "icons": { "claudeCode": "󰚩", "antigravity": "󰊭" } }
```

The ids are `claudeCode`, `codex`, `antigravity`, `anthropicAPI`, `openAIAPI`,
and Omarchy's own id for any other agent. Glyphs render in the bar's font, so
Nerd Font icons work.

### Admin API keys

Store the keys in your keyring, then turn on `anthropicApi` or `openaiApi`:

```bash
secret-tool store --label="TokenGauge Anthropic" service dev.tokengauge.apikeys account anthropic-admin
secret-tool store --label="TokenGauge OpenAI" service dev.tokengauge.apikeys account openai-admin
```

## What it sends

Log files and Antigravity conversation databases are read locally and never
leave your machine. Antigravity's databases have no published format, so an
`agy` update could stop its counts from showing.

Plan limits and other agents come from the records in
`~/.local/state/omarchy/agents/usage/`. Omarchy's `omarchy-agent-usage-update`
writes them, and it contacts each agent's own service using the login you already
have. Omarchy's Agents widget runs it while it's on your bar. If nothing has
updated the records for 15 minutes, TokenGauge runs it, skipping hidden agents.
Set `omarchyAgents` to `false` to neither read the records nor run the command.

The command is an Omarchy internal rather than a plugin API, so it may change.
If it's missing, `omarchyAgents` is off, or there's no usable record yet (such as
right after installing), TokenGauge falls back to reading Codex limits from its
logs and asking for Claude limits itself. For that it reads
the login in `~/.claude/.credentials.json` and asks `api.anthropic.com` at most
once every 5 minutes, through an undocumented endpoint that may change. The token
is never refreshed, so this can't sign Claude Code out, and it's never written
anywhere. If the endpoint is rate-limited, TokenGauge backs off for up to an hour
and shows the last result with a note.

Antigravity limits come from `agy -p /usage`, run at most once every 5 minutes.
`agy` contacts Google with its own login, and doesn't start a model turn.

Set `accountLimits` to `false` to stop Antigravity quota checks and Claude limit requests from TokenGauge in
both cases. Omarchy's Agents widget, if it's on your bar, still makes its own.

Cached results are in `~/.cache/tokengauge/`, shared by the widget on each
monitor. Hidden agents are listed in `~/.local/state/tokengauge/hidden.json`.

The Admin APIs are only called when you turn them on, at most once every 5
minutes per bar.

## Tests

```bash
python3 -m unittest discover tests
```

## License

[MIT](LICENSE)
