# AI x Web3 School Learning Plan

Start date: 2026-05-17

## Goal

Build a public proof-of-work trail for AI x Web3 School: daily learning notes, small experiments, task submissions, and actionable Handbook feedback.

## Learner Mode

Confirmed learner profile:

- AI: beginner
- Web3: beginner
- Coding: zero foundation
- Target: development, product research, content, and hackathon
- Daily time: 3-4 hours

Use a beginner-first path:

- Minimum path: read the assigned Handbook section and write a 5-10 sentence summary.
- Recommended path: add a glossary, one real-world analogy, one product question, and one open technical question.
- Challenge path: turn the topic into a tiny public artifact: diagram, prompt, checklist, explainer, product teardown, or very small code experiment.

## First Week Focus

1. Orientation: understand Handbook structure, WCB Learning page, repo workflow, and check-in flow.
2. Internet-to-Web3 bridge: what blockchains are, what wallets do, and why signatures matter.
3. AI basics: LLM, Prompt, Context, RAG, Agent.
4. First coding foundation: terminal, Git, Markdown, GitHub, and one tiny script.
5. Bridge topics: Chain-aware Context, Web3 Tool Use, Agent Workflow, Agent Wallet.
6. Feedback loop: convert confusing beginner questions into `handbook-feedback/` entries.

## Daily 3-4 Hour Rhythm

Use this as the default schedule unless WCB has a required live session or task:

- 30 min: open WCB Learning and identify today's exact task, deadline, and check-in entry.
- 60-75 min: read one Handbook page slowly and build a glossary.
- 45-60 min: produce one artifact: summary, diagram, content draft, product teardown, or tiny experiment.
- 30-45 min: record questions and turn useful confusion into Handbook feedback.
- 20-30 min: update daily note and prepare check-in draft.

## Four-Track Output Rotation

To support all target directions without scattering attention, rotate outputs:

- Developer: tiny scripts, Git/GitHub practice, environment setup notes, API or wallet flow sketches.
- Product research: user problems, market examples, product teardown, risk and permission analysis.
- Content: beginner-friendly explainers, glossary posts, diagrams, checklists.
- Hackathon: problem statements, demo ideas, MVP scope, safety boundaries, pitch notes.

## Daily Workflow

1. Open WCB Learning page and confirm today's course, tasks, meeting, and check-in entry.
2. Read the relevant Handbook pages.
3. Create or update `daily/YYYY-MM-DD.md`.
4. Generate a check-in draft in `submissions/`.
5. Manually submit on WCB or the check-in platform.
6. Add the submitted link or proof record back to the daily note.
7. Record Handbook questions or suggestions in `handbook-feedback/`.

## Reminder Preference

Morning and evening.

- Morning reminder: 09:00, plan today's minimum/recommended/challenge path.
- Evening reminder: 21:00, summarize output and generate check-in draft.

## Git Routine

Before committing:

```bash
git status --short
git add .
git commit -m "Update AI Web3 School learning notes"
git push
```

Do not create empty commits. Confirm before pushing to a public remote.
