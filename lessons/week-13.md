# Week 13: Kubernetes Basics

General knowledge. Goal is to read and discuss Kubernetes, not operate a cluster. **22%** of the Bangladesh postings mention it.

## Goal

Deploy your API to a local cluster; explain every object used.

## Why it exists

Kubernetes, across machines:

- keeps a declared number of containers running,
- replaces failed ones,
- rolls out new versions gradually,
- scales on load.

You declare desired state in YAML; the cluster makes it true.

## Objects to know

| Object | Purpose |
| --- | --- |
| Pod | One or more containers running together; smallest unit |
| Deployment | Keeps N identical pods running; rolling updates |
| Service | Stable name and address for a set of pods |
| Ingress | HTTP routing from outside the cluster to services |
| ConfigMap | Non-secret configuration |
| Secret | Sensitive configuration |
| Namespace | Named partition of the cluster |
| HorizontalPodAutoscaler | Changes replica count based on load |
| Job / CronJob | Run to completion, once or on a schedule |
| PersistentVolumeClaim | Storage that outlives a pod |

## A minimal deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rag-api
spec:
  replicas: 2
  selector:
    matchLabels: { app: rag-api }
  template:
    metadata:
      labels: { app: rag-api }
    spec:
      containers:
        - name: api
          image: rag-api:1.0.0
          ports: [{ containerPort: 8000 }]
          envFrom:
            - configMapRef: { name: rag-config }
            - secretRef: { name: rag-secrets }
          resources:
            requests: { cpu: "250m", memory: "256Mi" }
            limits:   { cpu: "1",    memory: "512Mi" }
          readinessProbe:
            httpGet: { path: /ready, port: 8000 }
          livenessProbe:
            httpGet: { path: /health, port: 8000 }
---
apiVersion: v1
kind: Service
metadata:
  name: rag-api
spec:
  selector: { app: rag-api }
  ports: [{ port: 80, targetPort: 8000 }]
```

## Ideas that interviewers ask about

- **Readiness probe**: ready for traffic? Fails → removed from the service, not restarted.
- **Liveness probe**: alive? Fails → restarted.
- **Requests and limits**: requests = what the scheduler reserves; limits = the cap. Over memory limit → container killed.
- **Rolling update**: new pods start and pass readiness before old ones stop.
- **Rollback**: `kubectl rollout undo deployment/rag-api`.

## Commands

```bash
kubectl get pods
kubectl describe pod <name>
kubectl logs <name> -f
kubectl apply -f k8s/
kubectl rollout status deployment/rag-api
kubectl rollout undo deployment/rag-api
kubectl port-forward svc/rag-api 8080:80
kubectl exec -it <name> -- sh
```

## AI workload notes

- **Pods calling model APIs** = ordinary web pods → scale on CPU or request rate.
- **Pods serving models** need:
  - GPU nodes and a GPU resource request,
  - slow-startup handling (model load),
  - scaling on queue length or latency, not CPU.
- **Long streaming connections** → generous ingress timeouts.
- **Graceful shutdown period** long enough to finish streams.

## Kubernetes or ECS?

| | ECS Fargate | Kubernetes |
| --- | --- | --- |
| Learning curve | Low | High |
| Portability | AWS only | Any cloud |
| Ecosystem | Smaller | Very large |
| Good for | Small teams on AWS | Larger platforms, multi-cloud, GPU serving |

## Do

1. Install `kind` or `minikube` and `kubectl`.
2. Load your image; apply the Deployment and Service above.
3. Port-forward and call the API.
4. Kill a pod; watch it come back.
5. Change the image tag; watch the rolling update; roll back.
6. Break the readiness probe; traffic stops but the pod stays.
7. Put the manifests in a `k8s/` folder in the repo.

## Checkpoint

- [ ] You can explain Pod, Deployment, Service and Ingress without notes.
- [ ] You performed a rolling update and a rollback.
- [ ] Manifests are in the repository.

## Interview questions

1. What is the difference between a liveness and a readiness probe?
2. What happens when a container exceeds its memory limit?
3. How does a rolling update avoid downtime?
4. How would scaling a model-serving pod differ from scaling an API pod?
