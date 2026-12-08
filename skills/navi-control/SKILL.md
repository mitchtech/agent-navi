---
name: navi-control
disable-model-invocation: false
description: >-
  Inspect and control Agent Navi sound notifications without changing pet selection.
  TRIGGER when: the user says "mute Navi", "unmute Navi", "Navi status",
  "turn off prompt sounds", "enable approval sounds", "Navi attention mode",
  "preview a Navi sound", "background agent sounds", "turn off agent completed",
  "usage resumed sound", "permission denied sound", "auto mode denied",
  "task completed sounds", "teammate idle sounds", "interrupt sound", or asks to
  inspect or adjust Agent Navi notifications.
  DO NOT TRIGGER when: the user wants operating system volume controls, unrelated
  notification settings, Agent Johnny 5 controls (use johnny5-control), Agent
  Warcraft controls (use warcraft-control), Agent Rocky controls (use rocky-control),
  Agent Star Wars controls (use starwars-control), Agent StarCraft controls (use
  starcraft-control), pet artwork repair, or pet selection through the host picker.
---

# Navi sound controls

Resolve this installed SKILL.md's directory. The bundled CLI is
`../../scripts/navi.mjs` relative to it. Run it with Node and a quoted absolute
path, rather than assuming a global `agent-navi` executable is installed.

- Inspect: `status`, `status --json`, `list`, or `config --effective`.
- Mute/unmute: `mute EVENT|all` or `unmute EVENT|all`.
- Presets: `preset attention` or `preset default`.
- Requested sound preview: `preview CLIP`.

Use `list` to resolve supported event and clip names. Translate a clear request
into the corresponding event: prompt sounds are `prompt_submitted`, approval
sounds are `approval_required`, questions are `input_required`, ready
notifications are `ready_for_input`, usage-limit warnings are `hearts_low` and
`out_of_hearts`, background-session completion is `agent_completed`, usage
resuming after a limit is `quota_resumed`, auto mode denials are
`permission_denied`, task and teammate notices are `task_completed` and
`teammate_idle`, and interruptions are `interrupted`. Ask only when the requested event is unclear.

Change preferences only when the user requests that change. Inspection and
troubleshooting do not imply muting, unmuting, applying a preset, or playing audio.
Always specify an event or explicit `all`. Global mute/unmute preserves event
preferences. Presets change event enablement and preserve clips and global mute.

Claude Code and Gemini CLI can also set a preset at install time. That is a
default: a saved `preset` wins, and `status` shows both. To change the
install-time choice itself, point the user to `/plugin configure navi@agent-navi`
(Claude Code) or `gemini extensions config agent-navi` (Gemini CLI).

Changes persist outside plugin caches and take effect on the next hook. Report
the resulting status. If `AGENT_NAVI_MUTE` overrides the saved preference, explain
that the user must change it in the agent's launch environment. Do not modify
shell startup files or host configuration automatically.

Pet installation and selection are independent. These controls never change
pets, register hooks, or approve agent actions.
