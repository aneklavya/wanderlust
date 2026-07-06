# MongoDB Troubleshooting Guide

## Project

Wanderlust Kubernetes Deployment

---

# Issue Summary

While deploying MongoDB in Kubernetes, the MongoDB pod repeatedly entered the `CrashLoopBackOff` state.

Example:

```bash
kubectl get pods -n wanderlust

mongo-deployment-xxxxx   0/1   CrashLoopBackOff
```

---

# Initial Symptoms

The pod continuously restarted.

```text
STATUS: CrashLoopBackOff
```

Earlier, another crash also showed:

```text
Exit Code: 139
```

which initially appeared to be a segmentation fault.

---

# Investigation Steps

## 1. Checked Deployment

Verified the deployment was mounting the Persistent Volume correctly.

```yaml
volumeMounts:
  - name: mongo-storage
    mountPath: /data/db

volumes:
  - name: mongo-storage
    persistentVolumeClaim:
      claimName: mongo-pvc
```

Everything looked correct.

---

## 2. Verified PVC

```bash
kubectl get pvc
```

Output:

```
STATUS: Bound
```

This confirmed the PVC was successfully attached.

---

## 3. Verified Persistent Volume

```bash
kubectl get pv
kubectl describe pv mongo-pv
```

PV was correctly bound to:

```
mongo-pvc
```

using

```
hostPath: /data/db
```

---

## 4. Verified Data on Worker Node

Since hostPath stores data on the worker node, SSH'd into the node where MongoDB was scheduled.

Checked:

```bash
sudo ls -la /data/db
```

Observed files:

```
WiredTiger
journal/
diagnostic.data/
mongod.lock
storage.bson
...
```

This confirmed MongoDB had already written data.

---

## 5. Checked MongoDB Logs

Used:

```bash
kubectl logs <mongo-pod> --previous -n wanderlust
```

The important error was:

```
Wrong mongod version

Found an invalid featureCompatibilityVersion document

version: "8.2"

expected "6.0" or "6.3" or "7.0"
```

---

# Root Cause

Originally the deployment used

```yaml
image: mongo:latest
```

At deployment time,

```
mongo:latest
```

resolved to

```
MongoDB 8.2
```

MongoDB 8.2 initialized the database and stored:

```
featureCompatibilityVersion = 8.2
```

Later, the deployment was changed to

```yaml
image: mongo:7.0
```

MongoDB 7.0 cannot read data files created by MongoDB 8.2.

As a result, MongoDB immediately exited during startup.

---

# Solution

Since this was a fresh development environment, existing data was not required.

Stopped MongoDB:

```bash
kubectl scale deployment mongo-deployment \
--replicas=0 \
-n wanderlust
```

Deleted the old database files from the worker node:

```bash
sudo rm -rf /data/db/*
```

Started MongoDB again:

```bash
kubectl scale deployment mongo-deployment \
--replicas=1 \
-n wanderlust
```

MongoDB started successfully.

---

# Final Deployment Image

Instead of using

```yaml
image: mongo:latest
```

the deployment now uses a fixed version:

```yaml
image: mongo:7.0
```

Pinning the version prevents unexpected upgrades.

---

# Lessons Learned

## Never use `mongo:latest`

Using `latest` can automatically pull a newer major version, causing storage compatibility issues.

Always pin a specific version.

Example:

```yaml
image: mongo:7.0
```

---

## Persistent Volumes Keep Old Data

Deleting a pod does **not** remove database files.

Deleting a deployment does **not** remove database files.

Deleting a PVC may not remove data if the PV reclaim policy is `Retain`.

Always verify what data already exists inside:

```
/data/db
```

---

## Check Logs First

The most useful command during troubleshooting was:

```bash
kubectl logs <mongo-pod> --previous -n wanderlust
```

This revealed the exact MongoDB startup error.

---

# Useful Commands

View pods

```bash
kubectl get pods -n wanderlust
```

View MongoDB logs

```bash
kubectl logs <mongo-pod> --previous -n wanderlust
```

Describe pod

```bash
kubectl describe pod <mongo-pod> -n wanderlust
```

View PVC

```bash
kubectl get pvc
```

View PV

```bash
kubectl get pv
```

Restart deployment

```bash
kubectl rollout restart deployment mongo-deployment -n wanderlust
```

Scale deployment

```bash
kubectl scale deployment mongo-deployment --replicas=0 -n wanderlust
kubectl scale deployment mongo-deployment --replicas=1 -n wanderlust
```

SSH into worker node and inspect data

```bash
sudo ls -la /data/db
```

Delete existing MongoDB data (Development Only)

```bash
sudo rm -rf /data/db/*
```

---

# Final Status

✅ MongoDB pod running

```
mongo-deployment-xxxxxxxxx   1/1 Running
```

✅ PVC Bound

✅ Persistent Volume Mounted

✅ MongoDB 7.0 Running Successfully

✅ Backend can now connect to MongoDB (after resolving any remaining cluster networking/DNS issues separately)

---

# Key Takeaways

- Always pin MongoDB image versions.
- Avoid using `mongo:latest` in Kubernetes.
- Persistent Volumes survive pod recreation.
- MongoDB major versions are not backward compatible.
- Read the pod logs before assuming storage or networking issues.
- Keep development and production MongoDB versions consistent.