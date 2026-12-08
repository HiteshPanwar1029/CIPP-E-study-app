# IAPP Prep: CIPP/E and AIGP

**A study app for two privacy and AI governance exams. It works out what you are about to forget, and asks you that.**

**[Try it live](https://hiteshpanwar1029.github.io/CIPP-E-study-app/)**. No login, and it works offline once installed.

![A practice question with the right answer, the reason, and why each other option is wrong](docs/screenshot.png)

## What it covers

| | CIPP/E (European privacy law) | AIGP (AI governance) |
|---|---|---|
| Exam outline | IAPP v1.3.3, 18 competencies | IAPP v2.1, 13 competencies |
| Practice questions | 116 | 191 |
| Flashcards | 47 | 42 |
| Full mock exam | 90 questions, 150 minutes | 100 questions, 180 minutes |

Both tracks share an extra AI and governance module with 62 questions. Progress is kept separately for each exam.

## How it helps you learn

- **Drill.** Spaced repetition (the FSRS algorithm) picks the next question from your past answers. Every answer explains why the other options are wrong and cites the law.
- **Mock exams.** Timed, weighted like the real exam, with no feedback until you submit.
- **Confusion pairs.** Quick rounds on things people mix up, such as controller and processor.
- **Dashboard.** Mastery by topic, what is due, and the answers you got wrong while feeling sure.

Readiness scores are a study guide, not a prediction that you will pass.

## Your data stays with you

There is no server, account or API key. Progress is stored in your browser. To move it to another device, export one file in Settings and import it there.

On a phone, open the live link and choose **Add to Home Screen** (iPhone) or **Install app** (Android).

## Run it locally

Needs Node 20 or newer.

```bash
npm install --legacy-peer-deps
npm run dev      # http://localhost:5173
npm run test
npm run build
```

| Folder | What is in it |
|---|---|
| `src/data/` | Questions, flashcards, case studies and law summaries |
| `src/lib/` | Scheduling, mock exams, statistics and storage |
| `src/session/` | The drill and mock exam screens |
| `src/routes/` | The main pages |

Built with React, TypeScript, Tailwind, Dexie and Vite. Design decisions are in [LOGBOOK.md](LOGBOOK.md), and current status is in [PROGRESS.md](PROGRESS.md).

## Content

The questions and explanations are original. Laws are cited by article and cases by name. This project is not affiliated with or endorsed by the IAPP.

## Attribution

Specified and directed by Hitesh Panwar. Built with Claude (Anthropic), using Claude Code.
