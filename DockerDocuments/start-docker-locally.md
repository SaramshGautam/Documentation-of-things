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
docker run --env-file <env> -p 8080:8080 --name myflask1 myflask
```

### Does the container exist / what’s its status?

```
# Show all containers (running + stopped)
docker ps -a

# Filter by name
docker ps -a --filter name=myflask1

# Just the status (exits non-zero if it doesn’t exist)
docker inspect --format '{{.State.Status}}' myflask1

```

### Gentle stop/remove instead of force

```
docker stop myflask1 # graceful stop
docker rm myflask1 # remove after stopped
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
docker buildx build --platform=linux/amd64 -t gcr.io/<project-name>/flask-app .
docker buildx build --platform=linux/amd64 -t gcr.io/be1251/flask-app .

docker push gcr.io/<project-name>/flask-app
docker push gcr.io/be1251/flask-app
```

### Google CLoud Run Deployment using Docker

```
gcloud run deploy flask-app   --image gcr.io/be1251/flask-app   --region us-central1   --platform managed   --allow-unauthenticated --set-env-vars FIREBASE_KEY_BASE64="$FIREBASE_KEY_BASE64"
```
