# UAT Prep Pro — Ethiopian University Entrance Exam Preparation

**UAT Prep Pro is an AI-assisted exam preparation platform for students preparing for university entrance exams in Ethiopia, including Addis Ababa University (AAU) and AASTU/ASTU tracks.** It combines subject practice, timed mock exams, progress analytics, and question-aware AI study support.

[Open the web app](https://uatprep-pro.vercel.app) · [AI implementation notes](docs/AI.md) · [Change history](CHANGES.md)

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-149eca?logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript)](https://www.typescriptlang.org/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ecf8e?logo=supabase)](https://supabase.com/)

## What students can do

- **Prepare by exam track and subject:** practice questions for AAU and AASTU/ASTU subjects.
- **Use study mode:** answer, check, and review the available explanation.
- **Take timed mock exams:** work under time pressure, navigate questions, flag items, and review results.
- **Review mistakes:** focus practice on questions answered incorrectly.
- **Track progress:** view accuracy, subject strengths and weaknesses, activity, and study goals.
- **Get AI hints and explanations:** receive a hint before answering and a short explanation or summary after answering.
- **Use the question-aware AI tutor:** ask follow-up questions about an unlocked question, subject to access and usage limits.
- **Generate an AI study report:** receive priorities and a suggested seven-day study plan based on recorded performance.
- **Access local payment support:** CBE and Telebirr payment submissions are manually reviewed and approved.

The available question count and content depend on the version of the question bank provisioned in the connected Supabase database. Exam formats, admission rules, fees, and dates can change; students should confirm official information with the relevant university.

## AI features and safeguards

The model is used as one component in a wider application flow. Important calculations and access decisions remain server-side.

| Feature | Implementation |
|---|---|
| Hints and explanations | Question-aware prompts; access is limited to signed-in students and available tracks |
| Premium tutor chat | Server checks access and usage limits; each conversation is grounded in one question |
| Answer-key handling | Before a student answers, the official key and explanation are omitted from the tutor prompt; the model may still solve the question independently |
| Chat history integrity | Assistant turns are HMAC-signed for the student and question; edited or unsigned history is rejected |
| Study report | Server code computes the statistics and plan facts; the model writes wording in a constrained structure |
| Output validation | Report shape and numeric claims are checked; a rule-based wording fallback is used after an unsuccessful retry |
| Evaluation | npm run ai:eval automatically samples real questions and checks answer hiding, agreement with the stored key, and resistance to an instruction override |

The automatic AI evaluation is a sampled engineering check, not proof that the tutor is always correct or pedagogically effective. The project documentation explains the checks and their limits in docs/AI.md.

## Application architecture

The application uses a Next.js web layer, server-side access and exam logic, Supabase PostgreSQL for application data, an OpenAI-compatible model provider for optional AI features, and a Telegram webhook for selected administrative workflows.

| Layer | Technology |
|---|---|
| Application | Next.js 16, React 19, TypeScript 5 |
| Database | Supabase PostgreSQL |
| Authentication | NextAuth with Google sign-in configuration |
| AI | Configurable OpenAI-compatible API; Groq settings are included in the environment template |
| Styling | Tailwind CSS 4 |
| Deployment | Vercel |
| Supporting integrations | Telegram webhook and manual CBE/Telebirr payment review |

## Run locally

### Requirements

- Node.js 20.9 or newer
- A Supabase project
- Google OAuth credentials for Google sign-in
- AI provider credentials if you want to enable model-backed features

### Setup

    git clone https://github.com/bekalutamene160-byte/uat-prep-pro.git
    cd uat-prep-pro

    npm install

Copy .env.example to .env.local and configure the Supabase URL/keys, authentication settings, and optional AI settings. Then run the SQL migrations in the Supabase SQL editor:

1. supabase/001_security_and_progress.sql
2. supabase/002_ai_features.sql

Start the Next.js development server:

    npm run dev

Open http://localhost:3000.

### Important: question-bank data is not included in this public checkout

The current .gitignore intentionally excludes data/question-bank/*.json because those local files contain answer keys. The public repository tree does not include those question-bank JSON files. A fresh clone therefore cannot run the question-bank import command until the authorized data files are supplied locally.

When you have the authorized files under data/question-bank/ and the required Supabase environment variables configured, preview and apply an import with:

    npm run questions:check
    npm run questions:apply

Do not commit answer keys or service-role credentials. The application needs a Supabase database that has been provisioned and seeded with the question records before the full student experience can be reproduced locally.

## Useful commands

| Command | Purpose |
|---|---|
| npm test | Run the application unit tests |
| npm run lint | Run ESLint |
| npm run typecheck | Generate/check TypeScript types |
| npm run build | Create a production build |
| npm run questions:check | Preview question-bank changes |
| npm run questions:apply | Apply authorized local question-bank files to Supabase |
| npm run questions:pull | Pull reviewed question records from Supabase to local files |
| npm run ai:check | Check AI provider configuration |
| npm run ai:eval | Run sampled AI tutor evaluations |
| npm run ai:verify | Run question-key verification tooling |

## Limitations and responsible use

- AI-generated hints, explanations, and chat replies can be incorrect.
- Not every answer key has been independently verified by a subject-matter expert.
- Automatic AI evaluation is sampled and does not replace human review.
- CBE and Telebirr payments are manually checked; this is not an automated payment-gateway integration.
- Progress currently records the latest attempt per question rather than a complete attempt-by-attempt history.
- University admission requirements and exam details can change. Always confirm them with official university sources.
- UAT Prep Pro is an independent project and is not affiliated with Addis Ababa University, AASTU, or ASTU.

## Author

Built by **Bekalu Tamene**.
