# Albania & Kosovo Quiz


## What this is

A quiz about Albania and Kosovo. Players need to answer multiple-choice questions about history, geography and culture. After the quiz, players can save their name and score, and the page shows all saved scores.

## How to run it

### With Docker Compose

For a fresh clone:

```bash
cp .env.example .env
docker compose up -d --build
```

Then open http://localhost:8080.

If a .env file already exists, keep it instead of overwriting it.

To stop the stack:

```bash
docker compose down
```

Saved scores remain in the named volume.

### Docker Hub image

The Stage 2 application image is named:

`irzaa/team-10:stage-2`

### Without Docker

You need Python 3.10 or newer and a running PostgreSQL database.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Set the DATABASE_URL environment variable using your
PostgreSQL connection details, then run:

```bash
uvicorn app.main:app --reload
```

Open http://127.0.0.1:8000 in your browser.
Stop the application with Ctrl+C.

## Team

| GitHub | Role |
|---|---|
| 1rza | Quiz questions |
| ai8-tp | Quiz page |
| tea-7 | Documentation |

## How we work

- We create a GitHub issue for each task and attach it to one of our three epics.
- Each task is completed on a separate branch linked to its issue.
- We open pull requests describing what changed and why, using `Closes #n` to link the issue.
- Another team member reviews the changes and leaves comments on specific lines of code when appropriate.
- Pull requests require at least one approval before being merged into `main`.
- We use our GitHub project board to track tasks as Todo, In progress, and Done.

## Sources

- 2026-11-16: `assessment-1-team-project.md`, used to check the Assessment 1 requirements.
- 2026-11-16: `ten-steps-to-stage-1.md`, used to check the GitHub workflow and submission checklist.

## Use of AI

2026-11-16: Claude (Anthropic), used for help with solving the merge conflict on the laptop. Checked against todays-lab.md and ten-steps-to-stage-1.md.
- 2026-11-16: ChatGPT (OpenAI), used for guidance on Git commands, creating issues and pull requests, and updating the README. Checked by comparing the instructions with the course assessment checklist and verifying changes in VS Code and GitHub.
- 2026-11-16: ChatGPT (OpenAI), used for suggestions on adapting the original HTML homepage into an Albania and Kosovo quiz introduction. Checked by reviewing the HTML changes in VS Code and the pull request diff on GitHub.
- 2026-11-17: ChatGPT (Open AI), used to help draft and improve quiz questions for the Albanian and Kosovo Quiz. Checked by reviewing the questions for accuracy and making sure they matched the project requirements.
- 2026-11-17: ai8-tp, ChatGPT, assistance with implementing multiple-choice quiz questions in HTML and JavaScript. Checked by testing the quiz functionality.
- 2026-12-16: ai8-tp, ChatGPT, assistance with Docker Compose and database configuration. Verified through local testing.
- 2026-12-16: ai8-tp, ChatGPT, assistance with quiz functionality and score submission. Verified through browser testing.
- 2026-12-16: ai8-tp, ChatGPT, guidance on Git commands and PR reviews. Verified on GitHub.
- 2026-12-16: ai8-tp, ChatGPT, assistance with technical documentation. Checked against the project configuration.
 
