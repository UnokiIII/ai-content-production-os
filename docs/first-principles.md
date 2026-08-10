# First principles

## The real problem

The bottleneck in AI content is not generating a sentence. It is maintaining
coherence across many small decisions:

1. Is the topic worth making?
2. What exactly is the claim?
3. What source can support it?
4. What should the viewer see?
5. Does the visual prove, explain, or merely decorate?
6. Do voice, subtitles, and visuals stay synchronized?
7. What did the last review teach us?

Without a shared system, these decisions live in separate chats, filenames,
and memory fragments. The result is slow work, unsupported claims, visual
repetition, and fixes that do not survive into the next episode.

## The system model

The minimum useful model is:

~~~text
input -> decision contracts -> production artifacts -> quality gates -> feedback
~~~

The agent is useful because it can read and update the contracts, not because
it replaces editorial judgment.

## The four durable contracts

- Topic contract: why this topic matters and who it is for.
- Evidence contract: which source supports which claim.
- Timeline contract: what is said and shown at each time range.
- Review contract: what failed, why it failed, and what rule changes next time.

## What this gives another creator

Another creator can replace the topic, sources, language, and platform while
keeping the same production logic. They get a starting system for reducing
context switching, making source choices explainable, coordinating narration
with visuals, and turning feedback into durable process improvements.

The system does not remove the need for taste, fact checking, copyright review,
or final human approval.
