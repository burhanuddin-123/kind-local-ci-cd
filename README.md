# Local CI/CD with kind

A zero-cost CI/CD pipeline that runs entirely on your own machine: a **self-hosted GitHub Actions runner** builds a Docker image, loads it into a local **kind** (Kubernetes-in-Docker) cluster and deploys it as a **CronJob**.

```
git push ─► GitHub Actions ─► self-hosted runner (your machine)
                               ├─ docker build
                               ├─ kind load docker-image
                               └─ kubectl apply -f kubernetes/etl-cronjob.yaml
```

Workflow: [`.github/workflows/main.yml`](.github/workflows/main.yml)

## What it deploys

`etl_script.py` fetches users from the public JSONPlaceholder API, transforms them with pandas and writes a CSV. The CronJob (`kubernetes/etl-cronjob.yaml`) runs it every 5 minutes with `imagePullPolicy: IfNotPresent`, because the image only exists locally.

## Prerequisites

Docker, [kind](https://kind.sigs.k8s.io/), `kubectl`, and a [self-hosted runner](https://docs.github.com/actions/hosting-your-own-runners) registered to your fork of this repo.

```bash
kind create cluster
```

## Verify a deploy

```bash
kubectl get cronjob
kubectl get jobs --watch
kubectl logs job/<job-name>
```

## Notes

- The container writes its CSV inside the pod and no volume is mounted, so check results through the logs. For persistent output, see the PVC approach in [`etl-gitops-config`](https://github.com/burhanuddin-123/etl-gitops-config).
- Self-hosted runners execute workflow code on your machine. Only use this on private repos or ones you control.

## License

MIT, see [LICENSE](LICENSE).
