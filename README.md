<h1 align="center">
  <a href="https://mitchtech.github.io/agent-navi/"><img src="assets/previews/banner.png" alt="Agent Navi: Hey! Listen! Sound cues for coding agents and a native Codex pet." width="100%"></a>
</h1>

<p align="center">
  <a href="https://github.com/mitchtech/agent-navi/actions/workflows/check.yml"><img src="https://github.com/mitchtech/agent-navi/actions/workflows/check.yml/badge.svg" alt="Checks"></a>
  <a href="https://github.com/mitchtech/agent-navi/releases/latest"><img src="https://img.shields.io/github/v/release/mitchtech/agent-navi?color=d9b45a&labelColor=13221c" alt="Release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/code-MIT-8fd8ff?labelColor=13221c" alt="Code: MIT"></a>
  <a href="pets/navi/LICENSE.txt"><img src="https://img.shields.io/badge/artwork-CC_BY_4.0-8fd8ff?labelColor=13221c" alt="Artwork: CC BY 4.0"></a>
</p>

<p align="center"><b>Your coding agent says <i>Hey! Listen!</i> when it needs you.</b></p>

<p align="center">
  <a href="https://mitchtech.github.io/agent-navi/#demo"><img src="assets/demo/demo-poster.jpg" width="720" alt="Agent Navi demo: a Claude Code session where Navi says Hey! as the prompt is submitted. Watch the 36-second video with sound."></a><br>
  <sub><a href="https://mitchtech.github.io/agent-navi/#demo">Watch the 36-second session demo with a reconstructed soundtrack</a></sub>
</p>

<p align="center">
  <a href="https://mitchtech.github.io/agent-navi/"><b>Preview Navi and the sounds</b></a> ·
  <a href="https://github.com/mitchtech/agent-navi/releases/latest/download/agent-navi-pet.zip">Download the pet</a> ·
  <a href="https://github.com/mitchtech/agent-navi/releases/latest/download/agent-navi-pet-web.webp">Web pet atlas</a> ·
  <a href="https://github.com/mitchtech/agent-navi/releases">Releases</a>
</p>

<table align="center">
  <tr>
    <td align="center"><img src="assets/previews/idle.gif" width="128" alt="Navi idle animation"><br><sub>Idle</sub></td>
    <td align="center"><img src="assets/previews/working.gif" width="128" alt="Navi working animation"><br><sub>Working</sub></td>
    <td align="center"><img src="assets/previews/waiting.gif" width="128" alt="Navi waiting animation"><br><sub>Waiting</sub></td>
    <td align="center"><img src="assets/previews/review.gif" width="128" alt="Navi review animation"><br><sub>Review</sub></td>
    <td align="center"><img src="assets/previews/failure.gif" width="128" alt="Navi blocked animation"><br><sub>Blocked</sub></td>
  </tr>
</table>

Navi sound notifications for coding agents and an **independent Codex pet**.
Native sound integrations for **Claude Code**, **Codex**, **Gemini CLI**, and **Antigravity CLI**, plus a small event
interface for other agents and scripts. One shared player supports macOS,
Linux, and Windows. The pet uses the host's native animation and activity states.

Agent Navi plays the five Navi voice clips from *The Legend of Zelda: Ocarina
of Time*. It runs locally, sends no telemetry, and never approves or blocks an
agent's actions. Inspired by [thephw/claude-meseeks](https://github.com/thephw/claude-meseeks).
Prefer a robot? The sibling project [Agent Johnny 5](https://github.com/mitchtech/agent-johnny5)
plays *Short Circuit* lines on the same events and ships its own
[Johnny 5 Codex pet](https://mitchtech.github.io/agent-johnny5/#pet). Prefer an orc?
[Agent Warcraft](https://github.com/mitchtech/agent-warcraft) plays *Warcraft III*
peon lines. Prefer an Eridian? [Agent Rocky](https://github.com/mitchtech/agent-rocky)
plays Rocky's lines from *Project Hail Mary*. Prefer a droid? [Agent Star Wars](https://github.com/mitchtech/agent-starwars)
plays R2-D2 and C-3PO. Prefer an SCV? [Agent StarCraft](https://github.com/mitchtech/agent-starcraft) plays *StarCraft*
unit lines. Enable one per host.

## Choose your setup

| Choice | Install | Requirements |
|---|---|---|
| Sounds only | [Agent plugin](#sounds-only) or standalone CLI | Node.js 22+ and local audio |
| Pet only | [Pet ZIP or CLI](#pet-only) | A host with compatible custom pets; no Node needed for ZIP |
| Both | Install each component independently | Both sets of requirements |

Installing the sound plugin never installs or selects a pet. Installing the
pet never enables audio hooks or changes your sound settings. To use both,
follow both installation sections. No background synchronization service runs.

## Sound requirements

- **Node.js 22 or newer**, with `node` on the agent's `PATH`.
- **macOS:** built-in `afplay`.
- **Linux:** `paplay`, `pw-play`, `aplay`, or `ffplay`, with a working local audio device.
- **Windows:** Windows PowerShell (`powershell.exe`), using `System.Media.SoundPlayer`.

No npm runtime dependencies, Bash, or `jq` are required. Windows hooks and audio
playback do not require Git Bash. A headless machine without an audio device
cannot play sounds on your laptop automatically.

## Sounds only

### Claude Code

```bash
claude plugin marketplace add mitchtech/agent-navi
claude plugin install navi@agent-navi
```

Inside a Claude Code session, the same steps are `/plugin marketplace add` and
`/plugin install`. Installing from `/plugin` asks for a sound preset; change it
later with `/plugin configure navi@agent-navi`. The `claude plugin install`
command does not prompt; add `--config preset=attention` to choose. This choice
needs Claude Code 2.1.271 or newer. The plugin also adds the **Navi Forest** and
**Navi Meadow** color themes to `/theme`.

### Codex

```bash
codex plugin marketplace add mitchtech/agent-navi
codex plugin add navi@agent-navi
```

Review and trust the installed hooks in Codex's hook settings before using them.
Installing or enabling the plugin does not automatically trust its hook commands.
Restart the agent after installation or updates.

### Gemini CLI

```bash
gemini extensions install https://github.com/mitchtech/agent-navi
```

Use a release containing the Gemini extension assets (v0.4.0 or later). Gemini
selects a self-contained ZIP for your platform from GitHub Releases. Review the
extension's hook consent prompt and restart Gemini. For local development:

```bash
npm run gemini
gemini extensions link ./dist/gemini
```

The repository root is for shared sources and discovery; Gemini's executable
hook file is included in the generated extension, not the source root. Install
published release assets rather than linking the repository root or a raw Git
branch. Installation asks for an optional preset setting, and the extension adds the
**Navi Forest** and **Navi Meadow** themes to `/theme`.
See [Gemini integration](docs/gemini.md).

### Antigravity CLI

```bash
agy plugin install https://github.com/mitchtech/agent-navi
```

Antigravity CLI (`agy`) has no permission or notification hook, so it gets
Hello! at session start and, when enabled, the completion, error, and
interruption cues. Approval and question alerts are not available there. See
[Antigravity integration](docs/antigravity.md).

### Running alongside the sibling plugins

Agent Navi, [Agent Johnny 5](https://github.com/mitchtech/agent-johnny5),
[Agent Warcraft](https://github.com/mitchtech/agent-warcraft),
[Agent Star Wars](https://github.com/mitchtech/agent-starwars),
[Agent Rocky](https://github.com/mitchtech/agent-rocky), and
[Agent StarCraft](https://github.com/mitchtech/agent-starcraft) respond to the
same events. Enable one per host unless you want a fairy and a robot talking
over each other. For example, `claude plugin disable navi@agent-navi` for
Claude Code, or `enabled = false` under `[plugins."navi@agent-navi"]` in
`~/.codex/config.toml` for Codex. Pets install independently, so a Navi pet can
keep flying while another plugin does the talking.

### Local development

```bash
git clone https://github.com/mitchtech/agent-navi.git
cd agent-navi
node scripts/navi.mjs doctor
```

Use `claude plugin marketplace add /absolute/path/to/agent-navi` for Claude Code or
`codex plugin marketplace add /absolute/path/to/agent-navi` for Codex, followed by
the same plugin installation command above.

### Standalone command

For the `agent-navi` command outside an agent plugin:

```bash
npm install -g github:mitchtech/agent-navi
agent-navi doctor
agent-navi play approval_required --session my-session --tool Bash
agent-navi preview listen
```

All commands also work as `node /path/to/agent-navi/scripts/navi.mjs ...`.
Standalone `play` and `preview` wait for the short clip; native hooks dispatch
playback to a detached worker so the agent can continue immediately.

## Pet only

### Download without Node.js

1. Download [agent-navi-pet.zip](https://github.com/mitchtech/agent-navi/releases/latest/download/agent-navi-pet.zip).
2. Extract its `navi` folder into `~/.codex/pets/`, or `pets/` inside your
   configured `CODEX_HOME`. Keep existing files if you already have a Navi pet.
3. Refresh the desktop pet picker and choose Navi, or enter `/pets Navi` in a
   supported interactive Codex CLI session.

### Install with the CLI

```bash
npm install -g github:mitchtech/agent-navi
agent-navi pet install
agent-navi doctor --pet
```

CLI installation copies the pet out of the package into your Codex home. It
does not select it, install hooks, play audio, or require an audio player.
Matching existing files remain untouched. A conflicting bundle requires
`agent-navi pet install --replace`, which preserves the complete previous folder
as a sibling backup. No symlink is installed or overwritten.

```bash
agent-navi pet status
agent-navi pet status --json
agent-navi pet uninstall
```

Uninstall removes only unchanged, CLI-managed pet files. Manually installed,
edited, or extra files are preserved for manual review. See [pet installation
and troubleshooting](docs/pets.md) for supported hosts, selection, and removal.
For web pet creation, use the [separate nine-row export](docs/pets.md#web-upload).
The repaired local atlas and web derivative retain the original files in the
repository and share the artwork license; they do not change existing installs.

## Sounds

| Shared event | Sound | Default |
|---|---|---|
| `session_started` | Hello! | On |
| `prompt_submitted` | Random Hey! / Look! | On |
| `approval_required` | Hey! | On |
| Approval for shell commands or file edits | Watch out! | On |
| Approval for a destructive command | Hey! Listen! | On |
| `input_required` | Listen! | On where available |
| `ready_for_input` | Listen! | On for Claude idle notifications |
| `turn_completed` | Listen! | Off |
| `hearts_low` | Watch out! | On with the heart meter |
| `out_of_hearts` | Hey! Listen! | On for Claude |
| `error` | Watch out! | Off |
| `tool_failed` | Watch out! | Off |
| `subagent_started` | Look! | Off |
| `context_compacting` | Listen! | Off |
| `session_ended` | Hey! | Off |
| `agent_completed` | Listen! when a Claude Code background session finishes | On for Claude |
| `quota_resumed` | Hello! when Claude Code resumes a task paused by a usage limit | On for Claude |
| `permission_denied` | Watch out! when Claude Code's auto mode denies a tool call | On for Claude |
| `task_completed` | Look! when an agent marks a task done | Off |
| `teammate_idle` | Listen! when an agent-team teammate goes idle | Off |
| `interrupted` | Hey! when you interrupt a Codex turn or cancel an Antigravity run | Off |

Watch out! is a cue for shell/file-change approvals, not a claim that the
operation is destructive. Hey! Listen! is the destructive-command cue, made by
joining the original Hey! and Listen! clips.

**Destructive commands** are recognized from the approval request's command:
`rm` with recursive and force flags, `git push --force` or `-f` (not
`--force-with-lease`), `git reset --hard`, `git clean -f`, `DROP TABLE`/`DATABASE`/`SCHEMA`,
`TRUNCATE TABLE`, `mkfs`, `dd of=`, `chmod -R 777`, `Remove-Item -Recurse -Force`,
and `rmdir /s`. The cue is louder, not a safety check: it never blocks,
approves, or logs the command. Only a yes/no flag leaves the hook process.

Subagent completion is silent. Idle/input notifications and completion events
are distinct; event availability depends on the host. See
[compatibility](docs/compatibility.md).

## Heart meter and usage alarms

Claude Code's `StopFailure` hook reports why a turn failed. Agent Navi maps
`rate_limit`, `billing_error`, and `account_on_hold` to `out_of_hearts` and
anything else to `error`. A `quota_auto_resume_disabled` notification also
plays `out_of_hearts`.

For a warning before you run out, add the heart meter to your status line. Its
five heart containers show how much of your tightest limit is left, 20% each.
It plays Watch out! once per session when usage crosses `hearts.lowPercent`
(80% by default), then Hey! Listen! at 100%. The status line runs outside the
plugin, so it needs the [standalone command](#standalone-command):

```json
{ "statusLine": { "type": "command", "command": "agent-navi statusline" } }
```

```text
🧚 ♥♡♡♡♡ 15% (7d) low
```

The meter reads Claude Code's 5-hour, 7-day, and spend-limit percentages when
your plan reports them. Set `hearts.budgetUsd` to also count a per-session
dollar budget against `cost.total_cost_usd`. A level re-arms when usage falls
back below it, as when a limit window resets. To keep an existing status line,
call `agent-navi statusline` from your own script with the same JSON on stdin.
Codex and Gemini have no equivalent hook; scripts there can run
`agent-navi play out_of_hearts`.

## Sound controls

```bash
agent-navi status
agent-navi mute prompt_submitted
agent-navi unmute prompt_submitted
agent-navi mute all
agent-navi unmute all
agent-navi preset attention
agent-navi preset default
agent-navi list
agent-navi config --effective
```

Changes persist immediately and apply to the next hook, without restarting.
Global mute/unmute preserves individual event preferences. The attention preset
enables approval, question, ready, background-completion, usage-limit, and
usage-resumed notifications while disabling session, prompt, completion, error,
and the other optional cues. The default preset restores event enablement
without changing your custom clips, audio directory, or global mute preference.

The bundled `navi-control` skill also handles requests such as "mute Navi" or
"turn off prompt sounds" inside supported agents. It uses the bundled CLI, so
no global npm installation is needed. Standalone examples require the CLI above.
`status --json` and `list --json` provide structured output.
Existing `input_required` overrides now apply to questions; mute `ready_for_input`
separately if you previously used that setting to silence Claude idle notifications. Status shows when
`AGENT_NAVI_MUTE` overrides the saved global mute setting.

## Configuration

Configuration stays outside plugin caches, so updates preserve your settings:

- macOS/Linux: `~/.config/agent-navi/config.json`, or `$XDG_CONFIG_HOME/agent-navi/config.json`.
- Windows: `%APPDATA%/agent-navi/config.json`.

Create the parent directory and save the settings you want to override:

```json
{
  "muted": false,
  "audioDir": "./audio",
  "cooldownMs": 1000,
  "hearts": { "budgetUsd": null, "lowPercent": 80 },
  "events": {
    "prompt_submitted": { "clips": ["hey"] },
    "approval_required": { "clips": ["hey"], "changeClips": ["watchout"], "dangerClips": ["hey-listen"] },
    "turn_completed": { "enabled": true },
    "error": { "enabled": true }
  }
}
```

Omit `audioDir` to use bundled clips. Relative directories resolve from the
configuration file's directory. Custom audio directories must contain
`hello.wav`, `hey.wav`, `listen.wav`, `look.wav`, `watchout.wav`, and
`hey-listen.wav`; use 16-bit
PCM WAV for compatibility with all players. Copy the clips to your own directory
before replacing them. Installed plugin files can be overwritten by updates.

An event's `clips` array selects one sound randomly; use one entry for a fixed
sound. `changeClips` applies only to shell/file-change approvals, and
`dangerClips` to destructive-command approvals, which take priority. Each event
accepts `enabled: false` to mute it independently. `agent-navi config` prints
the complete default configuration without writing anything.

| Environment variable | Effect |
|---|---|
| `AGENT_NAVI_MUTE` | `1` mutes; `0` unmutes; overrides `muted` |
| `AGENT_NAVI_CONFIG` | Explicit configuration file path |
| `AGENT_NAVI_AUDIO_DIR` | Overrides the audio directory |
| `AGENT_NAVI_STATE_DIR` | Overrides the local playback state directory |
| `AGENT_NAVI_DEFAULT_PRESET` | Install-time preset, below saved preferences (Gemini CLI setting) |

The install-time preset (Claude Code `userConfig`, exported as
`CLAUDE_PLUGIN_OPTION_PRESET`, or the Gemini CLI extension setting) replaces the
built-in defaults. A preset saved with `agent-navi preset` takes precedence over
it, and `agent-navi status` shows both.

Configure environment variables before starting the agent. Agent Navi suppresses
repeated events within `cooldownMs` for the same agent/session/event. A global
playback lock drops overlapping clips across sessions. Claude's delayed
permission notification is suppressed for at least 10 seconds after a matching
approval alert; a network permission notification without a preceding alert can
still play. State contains hashed event/session identifiers and timestamps only,
and inactive records are cleaned up after a day when another sound plays.

## Other agents

Call the shared interface when your agent emits an attention event:

```bash
agent-navi play session_started --session example
agent-navi play prompt_submitted --session example
agent-navi play approval_required --session example --tool apply_patch
agent-navi play input_required --session example
```

Completion and error events honor their configuration toggles. Integration
scripts should treat playback failures as advisory. No tool-call or transcript
polling is needed.

## Troubleshooting

```bash
node scripts/navi.mjs doctor
node scripts/navi.mjs preview hello
```

`doctor` reports configuration, paths, player availability, clips, enabled
events, and the optional pet. `doctor --pet` checks only the pet and works
without an audio player or valid sound configuration. Full `doctor` does not
require an optional pet to be installed. These commands operate
without playing anything. `preview` explicitly plays a clip even when
muted and bypasses event cooldown, but still respects overlap prevention. A busy
player is reported explicitly instead of silently skipping the preview. Neither command changes settings.

Native hooks exit successfully on malformed input, invalid configuration, missing
audio/player, or playback failure. They produce no prose or permission decisions.
Codex `Stop` and every Gemini hook emit only `{}` as neutral JSON required by those hosts. Run diagnostics
when sounds are missing, and check Node's availability and hook trust settings.

SSH, containers, WSL, and cloud sessions play on the machine executing the hook.
An audio bridge must already exist if you expect those sounds on another machine.
GitHub marketplace installation is the distribution path; this hook plugin is
not submitted to OpenAI's public plugin directory.

## Development

```bash
npm run check
npm test
npm run test:package
python3 -m pip install -r requirements-dev.txt
python3 scripts/check-pet.py
python3 scripts/build-assets.py
python3 scripts/package-release.py
npm run site
```

Tests simulate players and cover host payloads, configuration, deduplication,
overlap, failures, paths with spaces, and packaging. CI runs Node 22 and 24 on
macOS, Linux, and Windows. See [compatibility](docs/compatibility.md),
[migration](docs/migration.md), and [release notes](CHANGELOG.md).

Python/Pillow are development tools for asset validation and previews, not
runtime dependencies. The ZIP packager uses Python's standard library.
Preview generation never modifies the canonical sprite sheet. See
[distribution maintenance](docs/distribution.md) for releases and the site, and
[contributor instructions](CONTRIBUTING.md) for the project workflow.

## Credits and license

- Author: [Michael J. Mitchell / mitchtech](https://github.com/mitchtech).
- Navi, *The Legend of Zelda: Ocarina of Time*: Nintendo.
- Original plugin inspiration: [thephw/claude-meseeks](https://github.com/thephw/claude-meseeks).
- Sibling projects: [Agent Johnny 5](https://github.com/mitchtech/agent-johnny5), [Agent Warcraft](https://github.com/mitchtech/agent-warcraft), [Agent Rocky](https://github.com/mitchtech/agent-rocky), [Agent Star Wars](https://github.com/mitchtech/agent-starwars), and [Agent StarCraft](https://github.com/mitchtech/agent-starcraft).

Code and configuration: [MIT](LICENSE). Contributor rights in pet artwork:
[CC BY 4.0](pets/navi/LICENSE.txt), with [provenance and credit](pets/navi/NOTICE.md).
Bundled audio is excluded from both licenses; see the [audio rights
notice](audio/NOTICE.md). Third-party character rights and trademarks remain
with their owners.
