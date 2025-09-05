### Make dockerfile

- Create a file named 'Dockerfile'

#### Open Desktop Docker

cmd

```
open -a Docker
```

#### Check if Docker working

cmd

```
docker info
```

### Create env file inside the same directory

### Run Docker build locally to test

- Go to the folder with the app and env

cmd

```
docker build -t myflask .
```

- Run Locally

cmd

```
docker run --env-file <env> -p 8080:8080 myflask
```

### Docker build and push to gcr

cmd

```
docker buildx build --platform=linux/amd64 -t gcr.io/be1251/flask-app .
docker push gcr.io/be1251/flask-app
```

### Google CLoud Run Deployment using Docker

```
gcloud run deploy flask-app   --image gcr.io/be1251/flask-app   --region us-central1   --platform managed   --allow-unauthenticated --set-env-vars FIREBASE_KEY_BASE64="$FIREBASE_KEY_BASE64"
```
