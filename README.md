# HW-3: Running the HW-2 App on Kubernetes

## Overview

This project deploys the Flask application from HW-2 to a Kubernetes cluster using the Killercoda playground.

The app uses Redis to store and increment a visit counter. Kubernetes manages the application and Redis using Deployments and Services.

## Files

- `k8s/deployment.yaml` – Deploys the Flask application with readiness and liveness probes and CPU/memory requests and limits.
- `k8s/service.yaml` – Exposes the Flask application inside the cluster.
- `k8s/redis.yaml` – Deploys Redis and its Service.
- `k8s/configmap.yaml` – Stores application configuration.
- `k8s/secret-demo.yaml` – Contains a demo password for the Kubernetes Secret.

## Deploying

Run the following command from the project root:

```bash
kubectl apply -f k8s/
```

## Checking the Deployment

Check the Pods:

```bash
kubectl get pods
```

Check the Deployments:

```bash
kubectl get deployments
```

Check Services:

```bash
kubectl get services
```

Inspect the application Pod:

```bash
kubectl describe pod <app-pod-name>
```
(In my case I did kubectl describe pod hw2-app-6954fdc99d-4fznb and kubectl describe pod hw2-app-69c5fc86c7-srqc5, as you can see in my screenshots)

## Testing the Application

Forward the Service port to the local terminal:

```bash
kubectl port-forward service/hw2-service 8080:80
```

In a second terminal, test the endpoints:

```bash
curl http://localhost:8080/greet
curl http://localhost:8080/health
curl http://localhost:8080/ready
curl http://localhost:8080/visit
```

The `/visit` endpoint increments a counter stored in Redis.

## Observations

- Both the Flask application and Redis Pods reached the Running and Ready state.
- The application returned the expected response from `/greet`.
- `/health` returned a healthy status.
- `/ready` returned a ready status after the app successfully connected to Redis.
- The `/visit` counter incremented successfully, confirming communication between Flask and Redis through the Kubernetes Service.
- The readiness and liveness probes were visible in the Pod description.
- The configured CPU and memory requests and limits were applied to the application container.

## Screenshots

- `get-pods.png` – `kubectl get pods`, both Pods Running and 1/1
- `describe-pod-1.png`, `describe-pod-2.png` – `kubectl describe pod hw2-app-6954fdc99d-4fznb`
- `bonus1.png`, `bonus2.png` – readiness probe failing with 404, Pod at 0/1
- `killercoda1.png` to `killercoda8.png` – apply, services, port-forward, curl tests

## Secrets

The real password is kept in a local `local-secrets/` directory, which is listed in
`.gitignore`. It is NOT committed to Git, not copied into the Docker image, and
not included in this zip.

`k8s/secret-demo.yaml` contains a fake demo value only, so the manifests can be applied
and tested on Killercoda. The app reads the password from the `APP_PASSWORD`
environment variable, injected from the Secret `hw2-secret`.

## Readiness Probe Experiment (Bonus)

The readiness probe was temporarily changed to use a nonexistent endpoint (`/readiness-test-fail`).

The application Pod remained Running but became Not Ready (`0/1`). Kubernetes reported HTTP 404 readiness probe failures.

The container was not restarted (Restart Count 0), because a failing readiness probe only
stops traffic and does not trigger a restart. Because this was a rolling update, the old Pod
(`hw2-app-6954fdc99d-4fznb`) stayed `1/1` and kept serving traffic while the new Pod
(`hw2-app-69c5fc86c7-srqc5`) was unready.

The probe was restored to `/ready`, and the application returned to the Ready state.

## Cleanup

The Killercoda environment is temporary and its resources are removed when the session expires.