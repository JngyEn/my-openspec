# Review Checklist

<!--
╔═════════════════════════════════════════════════════════════════╗
║  REVIEW RULES — RE-READ BEFORE EVERY UPDATE TO THIS FILE        ║
╠═════════════════════════════════════════════════════════════════╣
║ 1. ONE question per round. Wait for user response.              ║
║ 2. ALWAYS provide concrete options + mark one as recommended    ║
║    with a brief reason. Never ask "what do you think?" bare.    ║
║ 3. PRIORITY: resolve Open Questions (Phase 2) before Phase 3.   ║
║ 4. Phase 1 first: understand & confirm intent, THEN challenge.  ║
║ 5. Mark checkbox ONLY when the item is genuinely resolved.      ║
║ 6. Do NOT proceed to next phase until current phase is done.    ║
║ 7. At start of each round, check Phase Progress to pick next.   ║
║ 8. If answer is in the codebase, resolve silently — only ask    ║
║    when human judgment is genuinely needed.                     ║
╚═════════════════════════════════════════════════════════════════╝
-->

## Review Progress

<!-- Mark [x] only when resolved. Do NOT mark Phase ready until all sub-items are done. -->

### Phase 1: Intent Alignment

- [ ] Review and summarize specs (key requirements, scenarios)
- [ ] Confirm specs match user intent
- [ ] Review and summarize design (key decisions, architecture)
- [ ] Confirm design matches user intent
- [ ] Identify and confirm any scope discrepancies

### Phase 2: Open Questions

- [ ] List all open questions from design.md
- [ ] Address each open question (recommendation → user decision)
- [ ] Update design.md with resolved answers

### Phase 3: Design Challenge

- [ ] Boundary conditions and edge cases
- [ ] Compatibility and migration concerns
- [ ] Error handling and failure modes
- [ ] Scope validation (too large? too small?)
- [ ] Hidden assumptions and implicit dependencies
- [ ] Technical trade-offs (alternatives considered)

### Artifact Updates

- [ ] All required changes synced to proposal.md
- [ ] All required changes synced to specs/\*_/_.md
- [ ] All required changes synced to design.md

### Ready

- [ ] All phases above complete → alignment-review.md can be written

---

## Q&A Log

<!-- Record each round here. This is the detailed decision log. -->

### Round 1 — <!-- topic / question -->

**Context:** <!-- what is being reviewed -->

**Question:** <!-- the exact question asked, with options and recommended answer -->

**User's Answer:** <!-- what the user chose -->

**Resolution:** <!-- what was decided and any follow-up -->

<!-- Repeat for each round -->

---

## Phase 1: Intent Alignment Details

<!-- Record the alignment discussion. What did the artifacts say? Did the user agree? -->

### Specs Summary & Confirmation

<!-- Summarize specs and record user confirmation -->

### Design Summary & Confirmation

<!-- Summarize design decisions and record user confirmation -->

---

## Phase 2: Open Questions Resolution

<!-- For each open question in design.md, record the discussion and decision -->

---

## Phase 3: Design Challenge Details

<!-- Record findings from the stress-test. What gaps were found? What was decided? -->

---

## Artifact Update Log

<!-- Record which upstream files were changed and why -->
