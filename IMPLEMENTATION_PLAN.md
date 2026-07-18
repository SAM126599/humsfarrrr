# Waypoint — Implementation & Deployment Plan

## 1. Architecture

```
                         ┌─────────────────────────────┐
   Browser  ── HTTPS ──▶ │   Cloud Run service          │
   (index.html,          │   (FastAPI + static frontend)│
    fetch calls)         │                               │
                         │   /            -> frontend    │
                         │   /api/plan    -> itinerary    │
                         │   /api/flashcards -> cards     │
                         │   /api/quiz    -> quiz         │
                         │   /healthz     -> health check │
                         └───────────┬──────────────────┘
                                     │ HTTPS (Anthropic API)
                                     ▼
                         ┌─────────────────────────────┐
                         │  Claude (claude-sonnet-5)    │
                         └─────────────────────────────┘

   Secret Manager  ── ANTHROPIC_API_KEY ──▶ injected as env var at runtime
   Artifact Registry ── holds the built Docker image
   Cloud Build ── builds image + deploys on every push (optional CI/CD)
```

One container serves both the API and the static frontend, so there's a single Cloud Run service to manage — simplest path to production for this scope.

## 2. Components built

| Component | What it does | File |
|---|---|---|
| Backend API | FastAPI service, 3 endpoints that call Claude and return structured JSON | `app/main.py` |
| Frontend | Single-page app (vanilla HTML/CSS/JS) — trip form, itinerary view, flashcards, quiz | `app/static/index.html` |
| Container | Packages backend + frontend into one image | `app/Dockerfile` |
| CI/CD | Cloud Build pipeline: build → push → deploy | `cloudbuild.yaml` |

**AI assistant behavior:** each endpoint sends a structured prompt to Claude and requires a strict JSON reply, which the backend parses and the frontend renders — this is what makes destination suggestions, itinerary, budget, and packing checklist all come from one coherent model call per trip, and flashcards/quiz from separate calls scoped to a destination.

## 3. Prerequisites

- A Google Cloud project with billing enabled
- `gcloud` CLI installed and authenticated (`gcloud auth login`)
- An Anthropic API key (from console.anthropic.com)
- Docker installed locally (only needed if you want to build/test the image locally; Cloud Build can also build remotely)

## 4. One-time GCP setup

```bash
# Set your project
export PROJECT_ID=your-gcp-project-id
export REGION=asia-south1        # pick the region closest to your users
gcloud config set project $PROJECT_ID

# Enable required APIs
gcloud services enable \
  run.googleapis.com \
  cloudbuild.googleapis.com \
  artifactregistry.googleapis.com \
  secretmanager.googleapis.com

# Create an Artifact Registry repo for the container image
gcloud artifacts repositories create waypoint-repo \
  --repository-format=docker \
  --location=$REGION \
  --description="Waypoint travel planner images"

# Store the Anthropic API key as a secret (never put it in code or the image)
printf "sk-ant-xxxxxxxxxxxxxxxxxxxx" | gcloud secrets create anthropic-api-key --data-file=-

# Grant the Cloud Run runtime service account access to the secret
gcloud secrets add-iam-policy-binding anthropic-api-key \
  --member="serviceAccount:$(gcloud projects describe $PROJECT_ID --format='value(projectNumber)')-compute@developer.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"
```

## 5. Deploy — Option A: fastest path (source deploy)

Cloud Run can build straight from source using Buildpacks/Cloud Build, no manual Docker steps:

```bash
cd travel-planner/app
gcloud run deploy waypoint \
  --source . \
  --region $REGION \
  --allow-unauthenticated \
  --set-secrets=ANTHROPIC_API_KEY=anthropic-api-key:latest \
  --memory=512Mi \
  --cpu=1 \
  --min-instances=0 \
  --max-instances=5 \
  --timeout=60
```

`gcloud` prints a `*.run.app` URL when it finishes — that's the live app.

## 6. Deploy — Option B: explicit build + push + deploy

```bash
cd travel-planner/app

# Build and tag the image
docker build -t $REGION-docker.pkg.dev/$PROJECT_ID/waypoint-repo/waypoint:v1 .

# Auth Docker to Artifact Registry
gcloud auth configure-docker $REGION-docker.pkg.dev

# Push
docker push $REGION-docker.pkg.dev/$PROJECT_ID/waypoint-repo/waypoint:v1

# Deploy that image to Cloud Run
gcloud run deploy waypoint \
  --image=$REGION-docker.pkg.dev/$PROJECT_ID/waypoint-repo/waypoint:v1 \
  --region=$REGION \
  --allow-unauthenticated \
  --set-secrets=ANTHROPIC_API_KEY=anthropic-api-key:latest
```

## 7. Deploy — Option C: CI/CD with Cloud Build (recommended for ongoing changes)

`cloudbuild.yaml` is already set up in the repo root. Connect it to a trigger so every push deploys automatically:

```bash
gcloud builds triggers create github \
  --repo-name=YOUR_REPO \
  --repo-owner=YOUR_GITHUB_USERNAME \
  --branch-pattern="^main$" \
  --build-config=cloudbuild.yaml \
  --region=$REGION
```

From then on, `git push` to `main` triggers: build image → push to Artifact Registry → deploy new revision to Cloud Run.

## 8. Post-deploy checks

```bash
SERVICE_URL=$(gcloud run services describe waypoint --region $REGION --format='value(status.url)')
curl $SERVICE_URL/healthz          # expect {"status":"ok"}
open $SERVICE_URL                  # or just paste the URL in a browser
```

Test each feature once live:
1. **Plan a Trip** tab → fill preferences → Generate itinerary → confirm destinations, day-wise plan, budget, packing checklist all render.
2. **Flashcards** tab → enter a destination → flip through cards.
3. **Quiz** tab → enter a destination → answer questions → see score.

## 9. Cost & scaling notes

- Cloud Run bills per request/CPU-time; with `min-instances=0` it scales to zero when idle — no cost while unused.
- Each `/api/*` call makes one Claude API call; cost is dominated by Anthropic API usage, not Cloud Run.
- `max-instances=5` is a safe starting cap to bound spend; raise it once usage patterns are known.
- Typical response time is a few seconds (waiting on the Claude call) — the 60s timeout in the deploy command gives headroom.

## 10. Security notes

- The Anthropic API key is never baked into the image or committed to source — it's injected at runtime from Secret Manager.
- `--allow-unauthenticated` makes the app publicly reachable, matching a consumer-facing planner; switch to `--no-allow-unauthenticated` + IAM if you want to restrict access instead.
- CORS is currently open (`allow_origins=["*"]`) since frontend and backend are same-origin in this deployment; tighten this if the frontend is ever split out to a different domain.

## 11. Suggested next iterations

- Add response caching (e.g. Memorystore/Redis) for repeated destination flashcard/quiz requests to cut API cost.
- Persist generated itineraries per user (Firestore) so people can revisit past trips.
- Add authentication (Identity Platform) if itineraries become user-specific.
- Swap the hand-rolled JSON parsing for Claude's structured output / tool-use mode for stronger schema guarantees.
