---
paths:
  - "docs/meetings/**"
---

# Meeting digests: separate what was said from what you noticed

A digest under `docs/meetings/` is a record of what participants said. Anything
you add while writing it (a gap you spotted, a follow-on question, a concern the
discussion implies) is your observation, not theirs, and must be labelled
`**[Digest note, not from the meeting]**`. Never put it in italics or parentheses
next to a quote: that renders in the same visual register as the meeting content,
and downstream docs cannot tell the two apart.

Unlabelled asides are how invented concerns enter a project. An aside travels
from a digest into an agenda and then a spec, looking sourced at every hop
because each doc cites the doc above it.

A labelled digest note is legitimate and often valuable. It just has to carry
its provenance, so that a later reader asking "who raised this?" gets the
honest answer.
