<div align="center">

![header](https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a5f,100:2563eb&height=200&section=header&text=Clozzr&fontSize=64&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=AI-Powered%20Deal%20Management%20for%20Canadian%20Mortgage%20Brokers&descAlignY=58&descSize=16&descColor=bfdbfe)

<br/>

[![Status](https://img.shields.io/badge/Status-In%20Development-2563eb?style=for-the-badge)]()
[![Stack](https://img.shields.io/badge/Stack-Next.js%20%7C%20TypeScript%20%7C%20Supabase-0f172a?style=for-the-badge)]()
[![Compliance](https://img.shields.io/badge/Compliance-PIPEDA%20%7C%20CASL-16a34a?style=for-the-badge)]()

</div>

---

## What is Clozzr?

Clozzr is a B2B SaaS platform built for **independent Canadian mortgage brokers** — the ones managing 20–50 active deals at once across multiple lenders, buried in email threads, missing condition deadlines, and manually chasing clients for documents.

Most brokers run their business out of a spreadsheet and an inbox. Clozzr replaces that with an intelligent deal workspace purpose-built for how Canadian mortgage deals actually work.

---

## The problem

A mortgage broker's day looks like this:

- 📂 Deals tracked across spreadsheets, sticky notes, and email folders
- 📄 Documents requested over email, re-requested again, then lost
- ⏰ Condition of financing deadlines missed because nothing sent a reminder
- 💬 Client follow-ups written from scratch every time
- 🔁 The same information re-entered into the LOS, the lender portal, and the CRM

Clozzr eliminates every one of these friction points.

---

## Core features

### 🗂️ Deal tracking
A clean pipeline view of every active deal — status, lender, client, key dates, and outstanding items at a glance. Each deal gets a unique identifier (`CLZ-XXXX`) that threads across all communications automatically.

### 📄 Document collection & AI verification
Brokers send clients a secure upload link. Clozzr's AI reads each document, verifies it matches what was requested (pay stub, NOA, T4, etc.), and flags discrepancies — no manual review required.

### 📋 Condition extraction
Clozzr reads lender commitment letters and automatically extracts conditions of financing — due dates, required documents, outstanding items — and creates a checklist the broker can track in real time.

### 🔔 Automated reminders
Deadline-aware reminders sent to clients and brokers before conditions expire. No manual follow-up, no missed dates.

### 💬 AI-assisted communications
Pre-drafted, context-aware messages for every stage of a deal — document requests, status updates, condition follow-ups. Brokers review and send in one click instead of writing from scratch.

---

## Tech stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 14, TypeScript, Tailwind CSS |
| Backend | Next.js API Routes, Supabase Edge Functions |
| Database | Supabase (PostgreSQL) — Canada Central region |
| Auth | Supabase Auth |
| AI | Anthropic Claude API |
| Infrastructure | Vercel (frontend), Supabase (backend + DB) |
| Email threading | Microsoft Graph API (Outlook integration) |
| Scheduling | Supabase pg_cron |
| Compliance | PIPEDA, CASL |

---

## Architecture overview

```
┌─────────────────────────────────────────────────────┐
│                   Next.js Frontend                   │
│         (Deal pipeline · Document upload UI)         │
└─────────────────────┬───────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────┐
│               Next.js API Routes                     │
│      (Deal logic · Document processing · Auth)       │
└──────┬──────────────┬──────────────────┬────────────┘
       │              │                  │
┌──────▼──────┐ ┌─────▼──────┐ ┌────────▼────────────┐
│  Supabase   │ │  Anthropic  │ │  Microsoft Graph     │
│  Postgres   │ │  Claude API │ │  API (Outlook)       │
│  + Auth     │ │  (AI layer) │ │  (Email threading)   │
└─────────────┘ └────────────┘ └─────────────────────┘
       │
┌──────▼──────────────────────────────────────────────┐
│            Supabase pg_cron + Edge Functions         │
│         (Scheduled reminders · Background jobs)      │
└─────────────────────────────────────────────────────┘
```

---

## Data & compliance

Clozzr is built from the ground up for the Canadian regulatory environment:

- **Data residency** — all data stored in Supabase Canada Central (Montreal) region, never leaves Canada
- **PIPEDA compliant** — Privacy Policy, consent flows, and data handling built to Canadian federal privacy law standards
- **CASL compliant** — all automated communications follow Canada's Anti-Spam Legislation requirements
- **Beta Participation Agreement** — brokers onboarded under a signed agreement covering data use, confidentiality, and service scope

---

## Pricing

| Plan | Price | Target |
|------|-------|--------|
| Starter | $99 CAD/mo | Independent brokers, 1–10 active deals |
| Pro | $199 CAD/mo | Growing brokers, 10–30 active deals |
| Team | $399 CAD/mo | Brokerages, 30+ deals, multi-user |

---

## Development status

- [x] Deal tracking pipeline
- [x] Unique deal identifier system (CLZ-XXXX)
- [x] Document collection with secure upload links
- [x] AI document verification
- [x] Condition of financing extraction
- [x] Automated reminders (pg_cron)
- [x] Privacy Policy, Terms of Service, Beta Participation Agreement
- [ ] Microsoft Graph API / Outlook integration *(in progress)*
- [ ] AI-assisted communications module *(in progress)*
- [ ] Chrome extension for LOS autofill *(roadmap)*
- [ ] Mobile-optimized broker view *(roadmap)*

---

## Why this exists

I'm a software engineering student who spent time in financial services at BMO. Watching how mortgage brokers actually work — the spreadsheets, the email chains, the missed deadlines — made it obvious that the problem wasn't a lack of software, it was software that wasn't built for how Canadian mortgage deals actually flow.

Clozzr is being built in the open as a real product, not a course project. If you're a mortgage broker and this resonates, I'd like to talk.

---

## Contact

**Nishant Gumber** — Builder

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nishant-gumber/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:nishantgumber123@gmail.com)

> ⚠️ This repository contains the public-facing product overview. The source code is maintained in a private repository.

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:2563eb,50:1e3a5f,100:0f172a&height=100&section=footer)
