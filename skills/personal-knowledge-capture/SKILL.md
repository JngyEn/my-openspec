---
name: personal-knowledge-capture
description: |
  Capture personal reflections, life lessons, source-based insights, ideas, and plans through conversation,
  then persist them either to Feishu knowledge docs or to local markdown files with
  change history. Use when the user wants to turn life experience, inspiration, or
  planning discussion into durable personal knowledge.
---

# Personal Knowledge Capture

This skill applies OpenSpec-style change/review/merge thinking to personal knowledge work.

It is for:
- personal experience reflection, such as renting, internship, interview, work, and life lessons
- idea exploration, such as product, technical, career, or life inspirations
- source-based reflection, such as insights after reading an article, Feishu doc, book excerpt, or research material
- planning discussions, such as goals, constraints, options, and next steps

It is not for:
- code implementation workflows
- one-off factual answers that do not need durable capture
- writing without user confirmation
- storing secrets, credentials, or raw private logs

## Core Flow

```text
initial chat -> draft -> review-checklist -> final -> merge/archive
```

The storage backend can be Feishu or local files. The thinking workflow is the same; only persistence differs.

## Step 1: Decide Storage Backend

Before generating any durable artifact, determine where the user wants the material stored.

Use Feishu mode when:
- the user explicitly says Feishu, Lark, knowledge base, wiki, doc, or cloud document
- Feishu tools are available and the user confirms a Feishu destination

Use local mode when:
- Feishu tools are unavailable
- the user asks to write locally
- the user wants portable markdown history
- the user does not want to configure Feishu yet

If unclear, ask one question:

> Do you want this captured into Feishu, or saved as local markdown files?

Do not assume a private Feishu space. Generic users must provide their own knowledge structure or local root.

For Feishu mode, read `references/storage-feishu.md`.
For local mode, read `references/storage-local.md`.

## Step 2: Classify Content Type

Choose the dominant type and load the matching reference:

| Signal | Type | Reference |
| --- | --- | --- |
| Experience, lesson, retrospective | Experience reflection | `references/type-experience-reflection.md` |
| Idea, inspiration, possibility | Inspiration discussion | `references/type-inspiration-discussion.md` |
| Article, document, book excerpt, research material, reading insight | Source-based reflection | `references/type-source-based-reflection.md` |
| Goal, decision, options, roadmap | Planning | `references/type-planning.md` |

If the discussion spans multiple types, pick the primary one and mention secondary angles in the draft.

## Step 3: Initial Chat

Goal: capture the shape of the thought, not exhaustively review it.

Ask light follow-up questions until either:
- the user says "that's enough", "先这样", "帮我整理一下", or equivalent
- the conversation covers: what happened / what the idea is, why it matters, current judgment, and uncertainty

Do not challenge conclusions yet. Challenge happens in review.

## Step 4: Draft

Use `references/draft-skeleton.md` plus the selected type reference.

Drafts should be structured synthesis, not raw chat logs.

Persistence:
- Feishu mode: create or update a Feishu draft after confirming destination
- Local mode: create `draft.md` under the change directory

## Step 5: Review Checklist

Use `references/review-checklist.md`.

The review has three phases:
1. Fact and intent alignment
2. Meaning extraction and pattern recognition
3. Action reconstruction and blind-spot challenge

Rules:
- Ask one question per round
- Provide concrete options
- Mark one option as recommended and explain why
- Update the draft/change artifact after each user decision
- Do not advance while the current phase gate is incomplete

## Step 6: Finalize and Merge

Use `references/final-skeleton.md`.

For a new topic:
- create the main topic document/page
- preserve the initial change record when supported by the backend

For an existing topic:
- create a change record
- merge the new insight into the main topic
- append the change link/path to the main topic's change history

## Hard Rules

- Always confirm storage backend before durable writing.
- In Feishu mode, always confirm the target location before writing.
- In local mode, always keep change history; do not only overwrite the main document.
- Do not dump raw chat logs unless the user explicitly asks for raw transcript archival.
- Keep private user-specific Feishu space IDs out of this reusable skill.
- Use the user's language for conversation and artifacts.
