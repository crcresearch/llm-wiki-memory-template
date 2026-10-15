---
type: concept
up: "[[Home]]"
tags: [fixture, concept]
extends: "[[Concept-B]]"
supports: "[[Concept-B]]"
related: "[[Source-X]], [[Concept-B]]"
---

# Concept A

A fixture concept page. It declares one frontmatter `extends` edge to
Concept-B, one `supports` edge to Concept-B, and one `related` edge written as a
MULTI-LINK STRING (`"[[Source-X]], [[Concept-B]]"`) — several wikilinks packed
into one quoted YAML string rather than a block list. Both forms are legal
authored frontmatter; the extractor must keep every target from either form
(issue LA3D-LLM-Agents/llm-wiki-colab#3: the string branch used to keep only
the first).

Body mentions of [Concept B](Concept-B) ([*partOf*](Edge-Types#partOf))
and [Source X](Source-X) emerge as `mentions` edges from the extractor.
The Concept-B mention uses Variant 1 inline annotation so the extractor
also emits a `partOf` typed edge alongside the `mentions` edge.
