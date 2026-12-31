# DevOps with Kubernetes configuration

Argo CD reads this repository's `main` branch. The [application repository](https://github.com/SebastianBoehler/devops-with-kubernetes) owns the source code, container builds and [release workflow](https://github.com/SebastianBoehler/devops-with-kubernetes/blob/main/.github/workflows/gitops.yaml). Each image tag identifies a source commit.

| Source push | Argo CD application | Kustomize directory | Namespace |
| --- | --- | --- | --- |
| `main` | [log-output](argocd/log-output.yaml) | [Log output and Ping-pong](log-output/) | `exercises` |
| `main` | [todo-staging](argocd/todo-staging.yaml) | [Staging](todo/staging/) | `staging` |
| Git tag | [todo-production](argocd/todo-production.yaml) | [Production](todo/production/) | `production` |

Both Todo overlays use the [same base](todo/base/). Each has separate storage, PostgreSQL and NATS. Staging logs notifications. Production forwards them to a webhook and saves the most recent database dump on a dedicated volume.

## Bootstrap

Start a fresh [local cluster](https://github.com/SebastianBoehler/devops-with-kubernetes#local-cluster) with port 8081 mapped to the load balancer. Run these commands from this repository. Create each database password once and keep it for the life of its volume.

```sh
kubectl create namespace argocd
kubectl apply --server-side -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/manifests/core-install.yaml
kubectl -n argocd rollout status deployment/argocd-repo-server
kubectl -n argocd rollout status statefulset/argocd-application-controller
for ns in exercises staging production; do
  kubectl create namespace "$ns"
  openssl rand -hex 32 | tr -d '\n' | kubectl -n "$ns" create secret generic postgres-password --from-file=PGPASSWORD=/dev/stdin
done
```

Export `WEBHOOK_URL` for a receiver you control. The [broadcaster](https://github.com/SebastianBoehler/devops-with-kubernetes/tree/main/broadcaster) sends the todo text. Keep this value outside Git.

```sh
printf %s "${WEBHOOK_URL:?Set WEBHOOK_URL}" | kubectl -n production create secret generic broadcaster-webhook --from-file=WEBHOOK_URL=/dev/stdin
kubectl apply -f argocd/project.yaml
kubectl apply -f argocd/log-output.yaml -f argocd/todo-staging.yaml -f argocd/todo-production.yaml
```

On an existing 4.9 cluster, apply just the last two commands to switch repositories. Leave the existing Secrets and volumes in place.

## Verify

The first production backup binds the archive volume on k3d. Run it immediately or wait until 02:00 UTC. Removing the cluster deletes the local archive.

```sh
kubectl -n production wait --for=create cronjob/todo-backup --timeout=5m
kubectl -n production rollout status deployment/todo-backend --timeout=3m
job=backup-$(date +%s)
kubectl -n production create job "$job" --from=cronjob/todo-backup
kubectl -n production wait --for=condition=complete "job/$job" --timeout=3m
kubectl -n argocd get applications
```

Expect all three applications to reach `Synced` and `Healthy`. Compare [staging](http://staging.localhost:8081/) with [production](http://production.localhost:8081/). Add a different todo in each and reload. Only the production item should reach the receiver. Check staging with `kubectl -n staging logs -l app=broadcaster --prefix --max-log-requests=6`.

Use `kubectl kustomize todo/staging` and `kubectl kustomize todo/production` to inspect the rendered manifests before committing configuration changes.
