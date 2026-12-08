# Gemini CLI integration

Install from GitHub Releases containing the extension assets:

```bash
gemini extensions install https://github.com/mitchtech/agent-navi
```

For a pinned release, add `--ref vX.Y.Z` with the release tag. Review hook consent, ensure Node.js 22+
and a local audio backend are on Gemini's PATH, and restart Gemini. Update with
`gemini extensions update agent-navi` and uninstall with
`gemini extensions uninstall agent-navi`.

## Settings and themes

Installation asks for an optional setting, stored by Gemini in the extension's
`.env` file:

| Setting | Environment variable | Values |
|---|---|---|
| Preset | `AGENT_NAVI_DEFAULT_PRESET` | `default` or `attention`; blank means `default` |

Change them with `gemini extensions config agent-navi`, or skip them with
`--skip-settings`. A choice saved with `agent-navi preset` takes precedence. Gemini
documents that extensions receive declared setting variables; that hook
commands receive them is assumed from that rule and covered by fixtures only.

The extension also adds the **Navi Forest** and **Navi Meadow** color themes. Pick
them in `/theme`, where they appear with `(agent-navi)` after the name.

If you move to Antigravity CLI, install the native plugin rather than running
`agy plugin import gemini`: the Gemini hook events do not exist in Antigravity.
See [Antigravity integration](antigravity.md).

## Packaging

Gemini discovers `hooks/hooks.json`, while Claude also automatically discovers
that filename. The source package keeps separate `hooks/claude.json`,
`hooks/codex.json`, and `hooks/gemini.json` registrations. `npm run gemini` builds
a self-contained extension in `dist/gemini`, putting only the Gemini hooks at
its default filename. Link that generated directory for local development.

The root `gemini-extension.json` provides shared version metadata and gallery
discovery. It does not make raw Git checkouts executable Gemini installations.
Use the packaged release or generated local directory.

Release assets named `darwin.agent-navi.zip`, `linux.agent-navi.zip`, and
`win32.agent-navi.zip` contain identical portable code. Separate names let Gemini
select the right extension when the release also contains pet and npm archives.
They include the shared runtime, sound clips, portable control skill, and optional
pet files. Installing the extension never installs or selects a pet.

## Events and behavior

| Gemini event | Navi event |
|---|---|
| SessionStart: startup, resume, clear | session_started |
| BeforeAgent | prompt_submitted |
| Notification: ToolPermission | approval_required, with Hey! Listen! when `details.command` is destructive |
| AfterAgent, outside a retry | turn_completed, off by default |
| PreCompress | context_compacting, off by default |
| SessionEnd | session_ended, off by default |

Questions, ready notifications, usage limits, and failures do not have mappings in
this adapter. `AfterTool` is not registered because it runs for every tool call.
Unknown notifications and retry completion are silent. Permission
notifications are advisory; Navi never returns approval or denial decisions.
Every hook returns neutral JSON, including invalid-input and configuration-error
paths. Playback is detached, so the hook does not wait for a sound to finish.

The extension path is substituted into a hook environment variable and read by
a Node bootstrap. It is never interpolated into shell source. Event bodies are
not logged or forwarded to a service.

Sources: [extension format](https://geminicli.com/docs/extensions/reference/),
[hook contracts](https://geminicli.com/docs/hooks/reference/), and
[release asset selection](https://geminicli.com/docs/extensions/releasing/).
Payload and package tests validate those contracts. Live Gemini interaction and
physical audio on every OS remain separate checks.
