# Sarah Fell - Tech Stack

## Overview
Lean, focused stack for recruitment operations.

---

## Current Stack

| Layer | Tool | Purpose | Status |
|-------|------|---------|--------|
| **Domain** | Netfirms | DNS, domain ownership | ✅ Active |
| **Frontend** | Vercel | Website hosting | ✅ Active |
| **Database** | PocketBase | DB, storage, auth | 🔄 Migrating |
| **Automation** | Make.com | Workflows, notifications | 🔄 To set up |
| **Intelligence** | Common Room | Visitor identification | 🔄 To set up |
| **ATS** | Linear | Candidate tracking | 🔄 To set up |
| **Scheduling** | Cal.com | Meeting scheduling | 🔄 To set up |

---

## Tool Stack Details

### Netfirms — The Address
- Domain: `staffingsolutionsbysarah.com`
- DNS management
- Points traffic to Vercel

### Vercel — The Building
- Hosts Next.js website
- Auto-deploys on GitHub push
- Environment variables for secrets

### PocketBase — The Back Office
- **Database:** Jobs, candidates, clients
- **Storage:** Resume PDFs
- **Auth:** Google sign-in
- **Free & self-hosted** or PocketBase Cloud

### Common Room — The Security Cam
- Identifies website visitors
- LinkedIn/GitHub activity tracking
- Lead intelligence before sign-in

### Make.com — The Messenger
- Connects all tools
- Automates notifications
- Updates Linear when resumes upload

### Linear — The Command Center
- ATS replacement
- Track: Vetted → Interviewing → Hired
- Attach Common Room profiles

### Cal.com — The Gatekeeper
- "Request a Meeting" flow
- Vet clients before booking
- Free & open source

---

## Data Flow

```
1. Visitor lands on Vercel site
   ↓
2. Common Room identifies visitor
   ↓
3. Candidate uploads resume
   → PocketBase stores file
   → Make.com triggers
   → Linear task created
   ↓
4. Sarah reviews in Linear
   → Sees Common Room profile
   → Sends Cal.com link
   ↓
5. Meeting scheduled via Cal.com
```

---

## Secrets Management

| Secret | Where |
|--------|-------|
| API Keys | Vercel Environment Variables |
| PocketBase URL | Vercel / .env |
| Make.com Webhooks | Vercel / .env |
| Common Room API | Vercel / .env |
| Linear API | Vercel / .env |

**Never commit secrets to GitHub.**

---

## Repository Structure

```
staffingsolutionsbysarah/
├── website/      # Next.js frontend (Vercel)
├── docs/         # AI Studio instructions, playbooks
├── config/       # Shared configs
└── automation/   # Make.com workflows, PocketBase setup
```

---

## Migration Status

| Item | From | To | Status |
|------|------|-----|--------|
| Website | sarah-fell-website-vercel-clone | staffingsolutionsbysarah/website | ✅ Done |
| Docs | - | staffingsolutionsbysarah/docs | 🔄 In Progress |
| Config | - | staffingsolutionsbysarah/config | ⏳ Pending |
| Automation | n8n | staffingsolutionsbysarah/automation | ⏳ Pending |
