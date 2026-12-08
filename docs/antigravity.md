# Antigravity CLI integration

Antigravity CLI (`agy`) replaces Gemini CLI for some Google plans. It loads
plugins rather than Gemini extensions. Install the native plugin:

```bash
agy plugin install https://github.com/mitchtech/agent-navi
```

For a local checkout, use `agy plugin install /absolute/path/to/agent-navi`.
Check the result with `agy plugin list` and the `/hooks` view. Node.js 22+ and a
local audio backend must be on the CLI's PATH.

Do not convert the Gemini extension with `agy plugin import gemini`. Its hook
events (`BeforeAgent`, `AfterAgent`, `Notification`) do not exist in
Antigravity, so an imported copy stays silent.

## Packaging

- `.antigravity-plugin/plugin.json` is the manifest. Antigravity prefers it over
  the root `plugin.json`, which stays the Codex and Agent Plugins manifest.
- The root `hooks.json` registers the hooks. Claude Code, Codex, and Gemini CLI
  do not read that file.
- Hook commands run with the plugin root as the working directory, so they call
  `node ./scripts/navi.mjs hook --agent antigravity`. No path is
  interpolated into shell source.
- `skills/navi-control` loads as an Antigravity skill.

## Events and behavior

| Antigravity event | Agent Navi event |
|---|---|
| `SessionStart` | `session_started` |
| `Stop`, `terminationReason` ERROR | `error`, off by default |
| `Stop`, USER_CANCELED | `interrupted`, off by default |
| `Stop`, MAX_TOKEN_BUDGET_EXCEEDED | `error`, off by default (Agent Navi has no output-limit cue) |
| `Stop`, any other reason | `turn_completed` |

`Stop` payloads with `continuationActive` are ignored, the same as Claude's
`stop_hook_active`. `PreToolUse`, `PostToolUse`, `PreInvocation`, and
`PostInvocation` run for every tool or model call and are not registered.
Antigravity has no permission or notification event, so approval, question,
and idle cues are not available there. Usage alarms and the heart meter are Claude Code
features.

Every hook prints `{}`, including on invalid input or configuration errors, and
never returns a decision. Playback is detached, so the hook returns
immediately. The conversation ID is stored only as a hash, for cooldowns.

Antigravity has no theme or install-time settings for plugins; use
`agent-navi preset`.

Sources: [hooks](https://antigravity.google/docs/hooks),
[plugins](https://antigravity.google/docs/plugins), and
[building plugins](https://antigravity.google/docs/build-plugins). Antigravity
CLI was not installed for this release: payload and package tests validate the
documented contract, not a live session. How `agy plugin install` resolves a
GitHub repository is not documented; the plugin is laid out at the repository
root.
