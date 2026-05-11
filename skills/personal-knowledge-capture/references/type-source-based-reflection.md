# Source-Based Reflection

Use this type when the user has read or watched source material and wants to turn it into a personal reflection, durable insight, or knowledge note.

Examples:
- article reading notes
- Feishu document reflections
- book excerpt insights
- report / paper takeaways
- video transcript reflections
- source material that changes or reinforces an existing personal judgment

The key difference from inspiration discussion is that this type has an explicit **Source / Reference**. The goal is not to reproduce the source, but to transform it into the user's own understanding, judgment, and reusable knowledge.

## Source Intake Rules

Read the source according to its form:

- Feishu/Lark doc URL: use the Feishu storage workflow and fetch the doc content
- Web URL: fetch the web page content
- Pasted text: use the pasted text directly
- Local file: read the file content

After reading, keep three layers separate:

1. **Source claims**: what the author/material says
2. **User reaction**: what resonated, annoyed, challenged, or connected
3. **User synthesis**: the judgment, model, principle, or action that should enter the knowledge system

## Initial Chat Strategy

Ask around four dimensions:

1. **Source summary**: what the material says
2. **Resonance**: what touched, surprised, challenged, or bothered the user
3. **Personal connection**: which user problem, experience, project, or long-term theme it connects to
4. **Transfer**: where this knowledge might be useful later

Pacing:
- First confirm the source is readable and complete enough.
- Summarize the source in 3-5 bullets and ask the user to confirm.
- Ask for the single most resonant point before expanding broadly.
- If the user only wants reading notes, keep it light. If the user wants knowledge sedimentation, push toward transfer and linkage.

## Core Content Substructure

```markdown
### Source / Reference

- Title:
- Link:
- Author / Source:
- Read time:
- Type: article / Feishu doc / paper / report / video / book excerpt / other

### Source Summary

<!-- Summarize the source in the user's words, no more than 5 points. -->
<!-- Keep author/source claims separate from user judgment. -->

### What Resonated

<!-- What the user agreed with, resisted, questioned, or connected to. -->

### My Understanding

<!-- How the user interprets the material and how it relates to their own questions. -->

### Transferable Knowledge

<!-- Reusable principles, models, judgments, checklists, or action heuristics. -->

### Uncertainty / To Verify

<!-- Claims or transfers that need verification or future observation. -->

### Next Actions

<!-- Concrete follow-up if any. -->
```

## Review-Specific Guidance

During review, pay special attention to:

- Phase 1: Is the source summarized accurately? Which points are source claims vs user claims?
- Phase 1: Is the target output a reading note, reflection, knowledge note, or action reference?
- Phase 2: Which existing user judgment does the source reinforce, challenge, or change?
- Phase 2: Should this link to existing Feishu/local documents or prior changes?
- Phase 3: Is the user merely copying the author's view without judgment?
- Phase 3: Is there misreading, overextension, or treating one source as conclusive evidence?
- Phase 3: In what future contexts will this knowledge be useful? Should it remain `to verify` instead of becoming a conclusion?

## Merge Rules

- New topic: create the main topic document/page and keep `Source / Reference` in the content.
- Existing topic: create a change record titled like `[change] YYYY-MM-DD reflection after reading <source title>`.
- When merging into the main topic, prioritize the user's understanding, transferable knowledge, and open verification items. The source summary can remain mainly in the change record.
