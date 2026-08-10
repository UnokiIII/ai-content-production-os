# Repair plan

## Fix

1. Generate natural continuous narration for the section.
2. Build the cue timeline from the resulting audio.
3. Regenerate subtitles from that timing.
4. Retimes visuals to the same cues.
5. Run a silence check and start/middle/end sync checks.
6. Replace repeated decorative beats with evidence or source context.

## Next-time guardrail

Never patch only one timing-dependent layer. If the voice changes, rebuild the
subtitles and visual timing from the same timeline.
