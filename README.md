# 🩺 AI Medical Scribe — Case Study

> **Full source is private (client / NDA).** This is a sanitized write-up of the architecture and engineering decisions. Happy to walk through the code in a call.

An AI medical scribe for a healthcare clinic: it records a clinician–patient consultation, transcribes it, and produces **structured, validated clinical notes** — turning a 10-minute conversation into editable, compliance-aware documentation.

## The problem
Clinicians lose hours a day to note-taking. Free-text dictation tools still leave a human to restructure everything into clinical fields. The goal: go from raw audio → schema-validated clinical note with minimal cleanup, while meeting healthcare data-handling expectations (HIPAA-aware).

## My role
End-to-end engineer — AI pipeline, backend, database/security model, and storage lifecycle.

## Architecture
```
Audio ─▶ Whisper (transcription) ─▶ GPT-4o (structured extraction)
                                          │
                                          ▼
                            Validated JSON clinical fields
                                          │
        FastAPI  ◀──────────────────────┘
          │
          ├─ Supabase Postgres  (encounters, Row-Level Security)
          ├─ Supabase Storage   (private bucket, per-user isolation)
          └─ Edge Functions + pg_cron (auto-delete audio after 48h)
```

## Key engineering decisions
- **Structured over free-text.** GPT-4o is constrained to emit validated JSON for clinical fields (Pydantic models), so downstream forms are reliable rather than best-effort parsing.
- **Security as a first-class concern.** Postgres **Row-Level Security** means a clinician can only ever read their own encounters — enforced at the database, not just the app. Full **RBAC** layer (admin/doctor roles, 17 granular permissions across 5 resources) plus audit logging for compliance.
- **Data minimization.** Raw audio lives in a private, per-user storage folder and is **automatically deleted after 48 hours** via scheduled Edge Functions (pg_cron) — you can't leak what you don't keep.

## Stack
FastAPI · OpenAI Whisper + GPT-4o · Supabase (Postgres, RLS, Storage, Edge Functions, pg_cron) · Pydantic · React/Next.js frontend

## Outcomes
- Audio → structured note in a single pass, editable by the clinician before save.
- Compliance-aware by design: RLS isolation, audit trail, automatic PHI cleanup.
- _Time-saved-per-encounter and adoption metrics available on request._

## Domains demonstrated
GenAI · speech-to-text · structured LLM output · secure backend design · healthcare data compliance · full-stack delivery
