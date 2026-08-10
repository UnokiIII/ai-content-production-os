# Feedback loop

Every negative review should become a structured learning item:

~~~text
problem
trigger
diagnosis
fix
next-time guardrail
~~~

## Example

- Problem: subtitles and visuals drifted after the voice changed.
- Trigger: only the subtitle file was regenerated.
- Diagnosis: the voice, subtitles, and visual timeline had different timing
  sources.
- Fix: regenerate all three from one shared cue timeline.
- Guardrail: never patch only one timing-dependent layer.

## Why this matters

An agent without memory repeats the same mistakes. A small, explicit feedback
record lets the next session preserve the useful layer and repair only the
broken layer.
