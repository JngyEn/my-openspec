# Review Checklist

<!--
╔═════════════════════════════════════════════════════════════════╗
║  REVIEW RULES — RE-READ BEFORE EVERY UPDATE TO THIS FILE        ║
╠═════════════════════════════════════════════════════════════════╣
║ 1. ONE question per round. Wait for user response. Check        ║
║    progress section at start of each round to pick next item.   ║
║ 2. ALWAYS provide concrete options + mark one as recommended    ║
║    with a brief reason. Never ask "what do you think?" bare.    ║
║ 3. Phases: 1 (confirm intent, walk through artifact decisions   ║
║    one by one) → 2 (resolve open questions from design.md)      ║
║    → 3 (stress-test design). Complete each before advancing.    ║
║ 4. Mark checkbox ONLY when the item is genuinely resolved.      ║
║ 5. If review reveals a change to proposal/specs/design:         ║
║    EDIT that upstream artifact immediately. Sync back —         ║
║    don't just note it in this file.                             ║
║ 6. If answer is in the codebase, resolve silently — only ask    ║
║    when human judgment is genuinely needed.                     ║
╚═════════════════════════════════════════════════════════════════╝
-->

## Review Progress

<!-- Mark [x] only when resolved. Do NOT mark Phase ready until all sub-items are done. -->

### Phase 1: Intent Alignment

- [ ] Walk through proposal and confirm key points
- [ ] Walk through specs and confirm key points
- [ ] Walk through design and confirm key points
- [ ] Resolve cross-artifact discrepancies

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

<!-- Record decision-by-decision alignment. Walk through each key point from the artifacts. -->

### Proposal

<!-- Key decisions from proposal. Record user confirmation or corrections. -->

### Specs

<!-- Key decisions from specs. Record user confirmation or corrections. -->

### Design

<!-- Key decisions from design. Record user confirmation or corrections. -->

---

## Phase 2: Open Questions Resolution

<!-- For each open question in design.md, record the discussion and decision -->

---

## Phase 3: Design Challenge Details

<!-- Record findings from the stress-test. What gaps were found? What was decided? -->

---

## Artifact Update Log

<!-- Record which upstream files were changed and why -->
