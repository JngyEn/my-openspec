# Local Storage Backend

Use when Feishu is unavailable, not configured, or the user wants local markdown.

## Root Directory

Default local root:

```text
personal-knowledge/
```

If a project already has a personal knowledge root, use the existing one. Otherwise ask before creating it.

## Directory Model

```text
personal-knowledge/
├── topics/
│   └── <topic-name>/
│       ├── index.md
│       └── changes/
│           └── YYYY-MM-DD-<change-name>/
│               ├── conversation.md
│               ├── draft.md
│               ├── review-checklist.md
│               └── final.md
└── inbox/
```

Files:
- `index.md`: current durable synthesis for the topic
- `conversation.md`: concise notes from the initial chat, not raw transcript unless requested
- `draft.md`: initial structured draft
- `review-checklist.md`: phase progress and Q&A decisions
- `final.md`: finalized change summary before merge

## New Topic Flow

1. Create `topics/<topic-name>/changes/YYYY-MM-DD-<change-name>/`.
2. Write `conversation.md`, `draft.md`, `review-checklist.md`, and `final.md` as the flow progresses.
3. Create `index.md` from the final output.
4. Add a `Change History` entry pointing to the change directory.

## Existing Topic Flow

1. Read `topics/<topic-name>/index.md`.
2. Create a new change directory.
3. Write draft/review/final artifacts in that change directory.
4. Merge durable content into `index.md`.
5. Append the change entry to `Change History`.

## Merge Rules

- Preserve previous `Change History`.
- Add new insight to the most relevant section rather than appending everything at the end.
- Keep uncertainty visible if it is unresolved.
- Prefer small edits to `index.md`; preserve the full episode in `changes/`.
