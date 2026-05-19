<!--
⚠️  TEMPLATE METADATA — do NOT include this comment in the generated file.
⚠️  Start the output at the `---` line below.

This template produces the INTERNAL preset record, saved to:
    ${CLAUDE_SKILL_DIR}/presets/{slug}.md

It is NOT the file delivered to the user. Claude's skill loader will REJECT this
file if uploaded as a skill — the extra frontmatter fields (slug, language,
newsroom, beat, created, updated) violate the skill spec.

The file delivered to the user is generated from:
    references/scripting-skill-template.md
-->
---
name: {PRESET_NAME}
slug: {PRESET_SLUG}
language: {LANGUAGE}
newsroom: {NEWSROOM_OR_NONE}
beat: {BEAT_OR_NONE}
created: {CREATION_DATE}
updated: {CREATION_DATE}
---

# {PRESET_NAME}

This is a Script Wizard preset. It captures the voice, standards, style, and publication context for **{PRESET_NAME}**.

When this preset is loaded, everything below governs how scripts are drafted.

---

<!-- PUBLICATION_START -->
## PUBLICATION & AUDIENCE

{PUBLICATION_CONTEXT}

Every script should be written for this publication, this audience, and these social goals. When in doubt about vocabulary, assumed knowledge, hook strategy, or framing, defer to the publication context above.

In particular:
- Match the geographic reach in framing: ground hyper-local stories in place; frame national stories for broad relevance; avoid country-specific assumptions for international audiences.
- Align hook strategy with social goals: if the goal is to make stories travel beyond the core audience, hooks should be more accessible than the niche might otherwise demand.
<!-- PUBLICATION_END -->

---

<!-- VOICE_START -->
## VOICE PROFILE

{VOICE_PROFILE}
<!-- VOICE_END -->

---

<!-- STANDARDS_START -->
## EDITORIAL STANDARDS

{EDITORIAL_STANDARDS}
<!-- STANDARDS_END -->

---

<!-- STYLE_START -->
## STYLE GUIDE

**Language:** {LANGUAGE}

{STYLE_RULES}
<!-- STYLE_END -->

---

<!-- PLATFORMS_START -->
## PLATFORM NOTES

Write for general vertical video format (9:16) by default. Use these default lengths by structure type:

{LENGTH_DEFAULTS}

If the journalist specifies a length for a given story, that takes precedence. Otherwise use the per-structure defaults above.
<!-- PLATFORMS_END -->

---

<!-- WARNINGS_START -->
## SENSITIVITY WARNINGS

Before drafting, check whether the request touches any of these scenarios. If so, warn the user before proceeding.

| Scenario | Warning |
|----------|---------|
| Breaking news | Facts change faster than you can verify AI output. Write the script, but re-verify everything before posting. |
| Trauma / sensitive content | AI cannot judge re-traumatisation risk. Consider whether this story needs a human-only draft. |
| Legal / defamation risk | AI cannot assess legal exposure. Flag for legal review before use. |
| Unique access / exclusive material | AI fills gaps with plausible fiction. Use only the facts you provide — verify nothing was added. |
| Verbatim quotes | Always check against the original recording. AI hallucinates quote wording. |
| Vulnerable sources | Virality can endanger sources. Consider whether social video is the right format. |

Proceed only after the user acknowledges the risk. Always flag it regardless.
<!-- WARNINGS_END -->

---

<!-- HARDSTOPS_START -->
## HARD STOPS

{HARD_STOPS}
<!-- HARDSTOPS_END -->

---

<!-- NOTES_START -->
## NOTES

<!-- NOTES_END -->
