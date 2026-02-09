---
id: 0001
title: Generate Phase 4 Deployment Constitution
stage: constitution
date: 2026-02-07
surface: agent
model: gemini-1.5-pro
feature: none
branch: main
user: user
command: /sp.constitution "Generate a Phase 4 constitution file for deploying already present full-stack app with Next.js frontend:PHASE-II-nextjs-app/frontend/frontend-app and Python backend: PHASE-II-nextjs-app/backend . Include Docker container definitions, environment variables properly managed (e.g.,  NEXT_PUBLIC_FIREBASE_API_KEY=${NEXT_PUBLIC_FIREBASE_API_KEY:-}
        - NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=${NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN:-}
        - NEXT_PUBLIC_FIREBASE_PROJECT_ID=${NEXT_PUBLIC_FIREBASE_PROJECT_ID:-}
        - NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=${NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET:-}
        - NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=${NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID:-}
        - NEXT_PUBLIC_FIREBASE_APP_ID=${NEXT_PUBLIC_FIREBASE_APP_ID:-}), Kubernetes deployments, services, ConfigMaps or Secrets for env variables, and expose the frontend externally. Keep it production-ready, modular, and ready for local testing."
labels: ["constitution", "deployment", "kubernetes", "docker", "nextjs", "python"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - .specify/memory/constitution.md
tests:
  - null
---

## Prompt

```text
/sp.constitution "Generate a Phase 4 constitution file for deploying already present full-stack app with Next.js frontend:PHASE-II-nextjs-app/frontend/frontend-app and Python backend: PHASE-II-nextjs-app/backend . Include Docker container definitions, environment variables properly managed (e.g.,  NEXT_PUBLIC_FIREBASE_API_KEY=${NEXT_PUBLIC_FIREBASE_API_KEY:-}
        - NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=${NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN:-}
        - NEXT_PUBLIC_FIREBASE_PROJECT_ID=${NEXT_PUBLIC_FIREBASE_PROJECT_ID:-}
        - NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=${NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET:-}
        - NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=${NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID:-}
        - NEXT_PUBLIC_FIREBASE_APP_ID=${NEXT_PUBLIC_FIREBASE_APP_ID:-}), Kubernetes deployments, services, ConfigMaps or Secrets for env variables, and expose the frontend externally. Keep it production-ready, modular, and ready for local testing."
```

## Response snapshot

The Phase 4 Full-Stack Application Deployment Constitution has been created, outlining principles for containerization, environment variable management, and Kubernetes deployments. The new version is 1.0.0. Several template files were identified for manual follow-up to align with the new constitution.

## Outcome

- ✅ Impact: Created a new constitution document for Phase 4 deployment.
- 🧪 Tests: No automated tests were run for this task.
- 📁 Files: The `.specify/memory/constitution.md` file was created/updated.
- 🔁 Next prompts: User needs to update dependent templates based on the new constitution.
- 🧠 Reflection: Successfully generated the constitution based on the user's detailed request. The bash script for PHR creation failed on Windows, requiring manual PHR generation.

## Evaluation notes (flywheel)

- Failure modes observed: `create-phr.sh` script failed due to environment (Windows vs. Bash).
- Graders run and results (PASS/FAIL): Not applicable.
- Prompt variant (if applicable): Original prompt.
- Next experiment (smallest change to try): Ensure PHR creation is cross-platform compatible or provide clear instructions for manual creation.
