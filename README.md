# MIDI Punch

Single-file Web MIDI translator: button/note/CC trigger in, curved CC fader/knob movement out.

- Compact binding table with arbitrary bindings; add/duplicate/delete, learn trigger per binding
- Output channel/CC, from/to, attack/hold/release, curve shape, momentary/hold/toggle
- Config autosaves in localStorage; export/import JSON
- Route output to IAC Bus for djay/OBS/VJDeck, or directly to hardware
- Serve over HTTPS/localhost in Helium/Chromium

Built because VJDeck automations do not support curves; MIDI Punch supplies the curve externally as CC movement.
- Per-binding min/max hard limits and invert toggle
- Preset curves apply to selected binding without changing trigger/output CC
- Grid UI: bottom-cut circular gauges, note/CC number inside, click executes, right-click edits, starts at 0 bindings
- Toggle checkbox and MIDI light feedback with inactive/on colours via separate LED output
- LED value-glow mode via Launchpad SysEx RGB, scaled between CC min/max limits
