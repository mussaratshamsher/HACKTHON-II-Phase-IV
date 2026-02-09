# 1: Constitution
"Generate a Phase 4 constitution file for deploying already present full-stack app with Next.js frontend:PHASE-II-nextjs-app/frontend/frontend-app and Python backend: PHASE-II-nextjs-app/backend . Include Docker container definitions, environment variables properly managed (e.g.,  NEXT_PUBLIC_FIREBASE_API_KEY=${NEXT_PUBLIC_FIREBASE_API_KEY:-}
        - NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=${NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN:-}
        - NEXT_PUBLIC_FIREBASE_PROJECT_ID=${NEXT_PUBLIC_FIREBASE_PROJECT_ID:-}
        - NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=${NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET:-}
        - NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=${NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID:-}
        - NEXT_PUBLIC_FIREBASE_APP_ID=${NEXT_PUBLIC_FIREBASE_APP_ID:-}), Kubernetes deployments, services, ConfigMaps or Secrets for env variables, and expose the frontend externally. Keep it production-ready, modular, and ready for local testing."

# run backend
python -m uvicorn src.main:app --reload        