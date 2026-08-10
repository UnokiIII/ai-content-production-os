# AI Content Production OS

[中文说明](README.zh-CN.md)

An evidence-led workflow for turning public information into publishable AI,
technology, and finance content with an AI agent.

This repository is a public teaching and reuse project. It is not a private
media archive, a one-click video generator, or an investment advisory system.

## Why this exists

One person can make one video with improvisation. The harder problem is making
good content repeatedly without losing research context, source traceability,
timing discipline, or lessons from previous failures.

This project treats content production as a system:

~~~text
public sources
    -> research and evidence
    -> topic selection
    -> script and claim map
    -> voice, subtitles, and visual timeline
    -> edit and export
    -> quality gates
    -> publication review
    -> feedback and next-version rules
~~~

The system helps one creator produce more consistently while keeping claims,
sources, and editorial decisions visible.

## Who it is for

- AI and finance creators building short explainers or news-flow videos.
- Solo creators who need a repeatable research-to-publish workflow.
- AI-agent practitioners who want persistent rules, memory, and handoffs.
- Teams that want a lightweight content production contract before automation.

## What you can reuse

1. Start with the workflow in core/.
2. Copy the contracts in templates/.
3. Walk through the three sanitized cases in examples/.
4. Add the Codex adapter from adapters/codex/ only if you use Codex.

The templates use relative paths and placeholder values. They do not require
the original author's computer, accounts, media library, or editing software.

## The public value

The reusable idea is not that an agent can write a script. The reusable idea
is that an agent can keep a production system coherent:

- a claim has an evidence need;
- an evidence need has a visual intention;
- narration, subtitles, and visuals share one timing source;
- quality failures become explicit repair rules;
- the next session can continue from a handoff instead of starting over.

## Case studies

| Case | What it demonstrates |
| --- | --- |
| examples/01_ai_finance_case | Topic-to-script-to-timeline production for an AI infrastructure story |
| examples/02_evidence_remix_case | Claim-to-evidence-to-visual selection with a source ledger |
| examples/03_failed_to_repaired_case | Turning sync, silence, and visual repetition failures into guardrails |

All cases are sanitized teaching examples. They contain no private account
data, local file paths, raw media, or publishing credentials.

## Important boundaries

- This repository does not promise views, revenue, or investment returns.
- Finance and crypto examples are for research and education, not financial
  advice.
- Public source material must still be checked for permission and licensing.
- The repository is a method and template library, not a private archive.

## License

Code and reusable configuration are MIT licensed. Documentation, templates,
and examples are CC BY 4.0. See LICENSE and LICENSE-DOCS.md.
