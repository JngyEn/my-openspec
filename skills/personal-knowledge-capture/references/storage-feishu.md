# Feishu Storage Backend

Use when the user wants to store personal knowledge in Feishu / Lark docs or wiki.

## Required Inputs

Before writing, ask the user to provide or confirm:
- Feishu space or wiki name
- target folder / wiki path / parent document
- whether this is a new topic or an update to an existing topic
- whether change history should be child documents under the main document

Do not assume a private knowledge space, hard-coded `space_id`, or pre-existing directory model.

## Destination Discovery

When Feishu tools are available:
1. Use Feishu search / wiki APIs to locate the target space or parent document.
2. Read directory or index rules if they exist.
3. Suggest the destination.
4. Ask for confirmation before writing.

If the target cannot be found, ask whether to create it or switch to local mode.

## Document Model

Recommended structure:

```text
<topic main document>
├── [change] YYYY-MM-DD <change-title>
├── [change] YYYY-MM-DD <change-title>
└── ...
```

The main document contains the current durable synthesis.
Each child change document preserves one thinking episode and its review decisions.

## New Topic Flow

1. Confirm target Feishu location.
2. Create draft document.
3. Run review checklist.
4. Convert draft to final main document.
5. Add `Change History` section with initial entry when applicable.

## Existing Topic Flow

1. Fetch current main document.
2. Create a child change document for this new thought episode.
3. Run draft and review inside the change document.
4. Merge durable updates into the main document.
5. Append the change document link to `Change History`.

## Evidence Requirement

Every write operation must return real Feishu evidence:
- document URL
- node token or document token
- updated parent path when available

Do not claim Feishu writing succeeded without real API evidence.
