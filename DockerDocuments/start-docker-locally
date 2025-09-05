Make dockerfile

cmd

```
open -a Docker
```

cmd

```
docker info
```

make env

Go to the folder with the app and env
cmd

```
docker build -t myflask .
```

Run Locally

cmd

```
docker run --env-file <env> -p 8080:8080 myflask
```

Docker build and push to gcr

cmd

```
docker buildx build --platform=linux/amd64 -t gcr.io/be1251/flask-app .
docker push gcr.io/be1251/flask-app
```
