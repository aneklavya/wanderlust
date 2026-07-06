# Wanderlust Kubernetes Deployment Troubleshooting

## Problem

The frontend loaded, but every API request failed with a network error
because the backend was not actually serving requests.

Initial symptoms:

-   Frontend accessible through the NodePort.
-   Backend service returned `Connection refused`.
-   Backend pod appeared **Running** but the application had crashed.
-   MongoDB and Redis services existed and DNS resolution worked.

## Investigation

### 1. Verified Kubernetes DNS

``` sh
kubectl run -it dns-test --image=busybox:1.36 --restart=Never -- nslookup mongo-service.wanderlust.svc.cluster.local
```

DNS successfully resolved `mongo-service`.

### 2. Tested backend service

``` sh
wget http://backend-service.wanderlust.svc.cluster.local:8080
```

Result:

    Connection refused

This indicated the Service existed but nothing was listening inside the
pod.

### 3. Checked backend logs

``` sh
kubectl logs -f deployment/backend-deployment -n wanderlust
```

Logs showed:

    Error connecting to Redis: Connection timeout

    MongooseServerSelectionError:
    getaddrinfo EAI_AGAIN mongo-service

The Node.js process crashed immediately after startup, so the Service
had no active application.

## Root Cause

The backend environment file contained an invalid configuration.

The `.env` file had become corrupted, with duplicated entries such as:

    NODE_ENV=DevelopmentMONGODB_URI=...

Because of the malformed environment variables, the application failed
to connect correctly to MongoDB during startup.

## Fix

Corrected the backend environment:

``` env
MONGODB_URI=mongodb://mongo-service/wanderlust
REDIS_URL=redis://redis-service:6379
PORT=8080
FRONTEND_URL=http://98.91.223.132:5173
NODE_ENV=Development
```

After updating the environment:

1.  Rebuilt the backend image.
2.  Pushed the new image.
3.  Restarted the backend deployment.

``` sh
kubectl rollout restart deployment/backend-deployment -n wanderlust
```

## Verification

Backend logs became:

    Server is running on port 8080
    Database connected: mongodb://mongo-service/wanderlust
    Redis Connected: redis://redis-service:6379

Services:

``` sh
kubectl get svc -n wanderlust
```

    backend-service   NodePort   8080:31100
    frontend-service  NodePort   5173:31000
    mongo-service     ClusterIP
    redis-service     ClusterIP

Application became fully functional.

## Lessons Learned

-   A pod in `Running` state does **not** guarantee the application
    inside is healthy.
-   Always inspect application logs after deployment.
-   Verify Kubernetes DNS separately from application configuration.
-   Keep `.env` files clean and avoid accidental concatenation or
    duplication.
-   Confirm database and Redis connectivity before troubleshooting
    Services or networking.

## Useful Commands

``` sh
kubectl get pods -n wanderlust
kubectl get svc -n wanderlust
kubectl logs -f deployment/backend-deployment -n wanderlust
kubectl describe pod <pod-name> -n wanderlust
kubectl rollout restart deployment/backend-deployment -n wanderlust
kubectl run -it dns-test --image=busybox:1.36 --restart=Never -- nslookup mongo-service.wanderlust.svc.cluster.local
```
