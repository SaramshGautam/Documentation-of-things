### 1. Go to the backend folder

```
cd to/the/folder
```

### 2. Build the image after update

```
docker buildx build --platform=linux/amd64 -t gcr.io/phaseprediction/prediction-backend .
```

### 3. Push docker image

```
docker push gcr.io/phaseprediction/prediction-backend
```

### 4. Gcloud image deploy

```
gcloud run deploy prediction-backend \
>   --image gcr.io/phaseprediction/prediction-backend \
>   --region us-central1 \
>   --platform managed \
>   --allow-unauthenticated \
>   --set-env-vars FIREBASE_KEY_BASE64="$FIREBASE_KEY_BASE64"
```

```

```
