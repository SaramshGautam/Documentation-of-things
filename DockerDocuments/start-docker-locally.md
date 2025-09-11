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

docker run --env-file <env> -p <host_port>:<container_port> myflask
docker run --env-file <env> -p 8080:8080 myflask
```

### Check what is running in what port in docker

```
sudo lsof -nP -iTCP:5000 -sTCP:LISTEN

```

```
docker ps --format "table {{.ID}}\t{{.Names}}\t{{.Ports}}"
# or filter
docker ps | grep 0.0.0.0:5000
# stop/remove if needed
docker stop <container_id>; docker rm <container_id>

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
