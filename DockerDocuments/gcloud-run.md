# Deploying Flask Backend to Google Cloud Run — Full Markdown Guide

## 1. Login to Google Cloud

```bash
gcloud auth login
```

## 2.1. Check you current project

```bash
gcloud config list
```

## 2.2. Set Your Project

```bash
gcloud config set project YOUR_PROJECT_ID
```

List projects:

```bash
gcloud projects list
```

## 3. Helpers

remove local images

```bash
docker system prune -af
docker builder prune -af
```

Enable Required APIs

```bash
gcloud services enable run.googleapis.com
gcloud services enable artifactregistry.googleapis.com
```

## 4. Create an Artifact Registry (Docker repo)

```bash
gcloud artifacts repositories create prediction-backend-repo \
 --repository-format=docker \
 --location=us-central1 \
 --description="Repo for PolyFlux prediction backend"
```

## 5. Authenticate Docker to Artifact Registry

```bash
gcloud auth configure-docker us-central1-docker.pkg.dev
```

## 6. Build the Docker Image

```bash
cd prediction-flask-backend
docker build -t us-central1-docker.pkg.dev/YOUR_PROJECT_ID/prediction-backend-repo/prediction-backend:latest .
```

## 7. Push the Image to Artifact Registry

```bash
docker push us-central1-docker.pkg.dev/YOUR_PROJECT_ID/prediction-backend-repo/prediction-backend:latest
```

## 8. Deploy to Cloud Run

```bash
gcloud run deploy prediction-backend \
 --image us-central1-docker.pkg.dev/YOUR_PROJECT_ID/prediction-backend-repo/prediction-backend:latest \
 --platform managed \
 --region us-central1 \
 --memory 4Gi \
 --allow-unauthenticated
```

## 9. View the Deployed Service URL

```bash
gcloud run services describe prediction-backend \
 --region us-central1 \
 --format="value(status.url)"
```

## 10. Update Deployment After Code Changes

```bash
docker build -t us-central1-docker.pkg.dev/YOUR_PROJECT_ID/prediction-backend-repo/prediction-backend:latest .

docker push us-central1-docker.pkg.dev/YOUR_PROJECT_ID/prediction-backend-repo/prediction-backend:latest

gcloud run deploy prediction-backend \
 --image us-central1-docker.pkg.dev/YOUR_PROJECT_ID/prediction-backend-repo/prediction-backend:latest \
 --region us-central1 \
 --platform managed \
 --allow-unauthenticated
```

## 11. Check Cloud Run Logs

```bash
gcloud logs read --project=YOUR_PROJECT_ID --limit=1000 --freshness=1h
```

Or service-specific:

```bash
gcloud logs read "run.googleapis.com%2Fprediction-backend" --limit=500
```

## 12. Delete the Service

```bash
gcloud run services delete prediction-backend --region us-central1
```

## 13. Delete the Artifact Registry Repo

```bash
gcloud artifacts repositories delete prediction-backend-repo
 --location=us-central1
```
