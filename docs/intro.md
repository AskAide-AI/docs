---
title: "AskAide AI Documentation"
description: "Start here: what AskAide AI is, how its three services fit together, and where to find setup guides, feature docs, and API reference."
sidebar_position: 10
---

# AskAide AI Documentation

Welcome to the AskAide AI knowledge base. This site documents the services that make up AskAide AI.

## Architecture Overview

```
Browser
  └─▶ Frontend (Vite :5173)
        └─▶ Backend (Express :4000)
              └─▶ AI Service (FastAPI :8000)
```

Frontend never calls AI Service directly — everything is proxied through Backend.

## Services

| Service | Stack | Purpose |
|---------|-------|---------|
| [Frontend](/docs/frontend/overview) | React 18 + Vite + Tailwind | Student, teacher, principal, parent & admin SPA |
| [Backend](/docs/backend/overview) | Express.js + MongoDB | API server, auth, business logic, scheduled jobs |
| [AI Service](/docs/ai-service/overview) | FastAPI + Python | RAG, embeddings, LLM, question gen |
| [Shared Contracts](/docs/shared-contracts/overview) | TypeScript + JSON Schema | Cross-repo type & API definitions |

## Repository Quick Reference

Each section covers:
- **Architecture** — system design, data flow, routing
- **Features** — key capabilities and how they work
- **Development** — setup, conventions, testing
- **Reference** — environment variables, API endpoints

## What the Platform Does

- **Students:** chapter-wise AI-generated practice (Classes 6–12) with explanations, topic mastery tracking, quizzes, streaks, badges and a weekly leaderboard
- **Challenge a friend:** turn a finished practice session into a link friends can play without an account
- **Refer & Earn:** invite friends; when a friend answers 3 questions, both get a free practice paper and a streak shield
- **Notifications:** an in-app bell for challenge plays, friends joining, gifts, badges, class activity, fixed reports and absence alerts to parents
- **Board Sprint:** step-marked answers to CBSE Class 10 and 12 board papers that students mark themselves against; the 2023 papers are free ([pricing](https://askaide.in/pricing) for the rest)
- **Teachers:** free self-signup (email or Google), class join links, class dashboards, quizzes, question papers and an AI assistant
- **Schools:** School Ops for principals and teachers (fees, attendance with automatic absence alerts to parents (app, or WhatsApp), timetable, gradebook, transfer certificates, student import, year-end promotion and CSV exports)
- **Principals, parents and admins:** school-level dashboards, linked children's progress, curriculum and chapter PDF management
- **Free for everyone:** CBSE previous-year papers for Class 10 and 12 with marking schemes, sample papers, syllabus and date-sheet pages, a free paper generator and Try Now practice, all without signup
- **Everyone:** edit your name and change your sign-in email with a confirmation code

For the details, see the [End-User Guide](/docs/reference/user-guide) and the [API Reference](/docs/reference/api-reference).

## Quick Start

```bash
# Frontend
cd frontend && npm install && npm run dev

# Backend
cd backend && npm install && npm run dev

# AI Service
cd ai-service && pip install -r requirements.txt && uvicorn main:app --reload --port 8000
```

See [Getting Started](/docs/reference/getting-started) for detailed setup.
