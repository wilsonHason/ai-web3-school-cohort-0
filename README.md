# AI Web3 School Learning Journal

Personal learning journal and proof-of-work for AI x Web3 School.

## Fixed Links

- AI x Web3 School Handbook: https://aiweb3.school/zh/handbook/
- WCB course page: https://web3career.build/zh/programs/AI-Web3-School
- WCB Learning page: https://web3career.build/zh/programs/AI-Web3-School#tab=learning
- WCB Agent API docs: https://web3career.build/llms.txt
- GitHub: https://github.com/
- GitHub CLI: https://cli.github.com/

## Directory Map

- `profile.md`: learner profile and preferences
- `learning-plan.md`: current learning plan and weekly rhythm
- `daily/`: daily notes, check-in drafts, and proof-of-work logs
- `tasks/`: course tasks and deliverables
- `experiments/`: hands-on prototypes and technical experiments
- `handbook-feedback/`: questions, fixes, and suggestions for Handbook pages
- `hackathon/`: project ideas, notes, and build logs
- `submissions/`: drafts or records for external submissions
- `templates/`: reusable daily/task note templates

## Privacy Rules

This repository is intended to be public by default. Do not commit:

- API keys, private keys, seed phrases, passwords, tokens, or cookies
- private wallet addresses that should not be linked to this identity
- unpublished contact information, meeting links, or private community links
- other people's personal data
- WCB Agent API secrets such as `WCB_AGENT_SECRET_API_KEY`

## GitHub Setup Status

- Local repository: initialized in this workspace
- GitHub CLI: installed, pending `gh auth login`
- Remote GitHub repository: https://github.com/wilsonHason/ai-web3-school-cohort-0
- Confirmed repo name: `ai-web3-school-cohort-0`
- Confirmed visibility: public
- Reminder preference: morning and evening, set in this thread at 09:00 and 21:00

Recommended setup after installing GitHub CLI:

```bash
gh auth login
gh auth status
gh repo create ai-web3-school-cohort-0 --public --description "Personal learning journal and proof-of-work for AI x Web3 School" --source . --remote origin --push
```

Before running the repo creation command, confirm the repo name, visibility, and local path.
