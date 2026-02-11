# TaxCraft AI

AI-assisted IRS-compliant tax workflow. Upload bank statements, income forms, receipts, and questionnaires to generate:

- Normalized transaction ledger aligned with IRS schedules
- Automated categorizations + reconciliation highlights
- Tax-saving recommendations (credits, deductions, payment strategies)
- Form 1040 + schedule readiness tracker and CPA handoff pack

## Tech Stack
- Next.js 14 App Router + TypeScript
- Tailwind CSS design system foundation
- Local-first storage (Supabase/Postgres hooks coming later)
- ESLint + TypeScript strict mode

## Getting Started
```bash
npm install
npm run dev
```

Environment variables (`.env.local`):
```
NEXT_PUBLIC_APP_ENV=local
SUPABASE_URL=
SUPABASE_ANON_KEY=
OPENAI_API_KEY=
```

## Roadmap (Milestone 0 → 3)
1. Auth + uploader + doc inventory
2. Parsing pipelines + ledger builder
3. Intelligence engine (recommendations + form triggers)
4. Tax Pack export + CPA collaboration
```
