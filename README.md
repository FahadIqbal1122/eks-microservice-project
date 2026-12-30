# Podinfo on Amazon EKS

This project runs [podinfo](https://github.com/stefanprodan/podinfo), a small demo microservice, on Amazon EKS with a Redis cache. It is exposed through an AWS load balancer and scales automatically with CPU load.

The focus is the Kubernetes setup around the app: configuration, health checks, resource limits, autoscaling, and public access.

## Architecture

```
                Internet
                   |
        AWS Network Load Balancer
                   |
          +-----------------+
          |     podinfo     |   2-10 pods, scaled by the HPA
          +-----------------+
                   |
          +-----------------+
          |      Redis      |   1 pod
          +-----------------+

   Namespace: app-prod, on a 3-node EKS cluster
```

The load balancer forwards each request to one of the podinfo pods. Podinfo connects to Redis through an internal Service named `redis`.

## How it works

- **Configuration:** The greeting and page color come from a ConfigMap, and the token comes from a Secret. Changing the greeting only takes a config update and a rollout restart, not a new image.
- **Health checks:** Liveness probes restart unhealthy pods. Readiness probes keep traffic away from pods that aren't ready.
- **Resources:** CPU and memory requests and limits are set on the containers.
- **Autoscaling:** A Horizontal Pod Autoscaler targets 50% average CPU, with 2 to 10 replicas.
- **Public access:** A `LoadBalancer` Service exposes the app. The repo also includes an ALB Ingress manifest as an alternative.

## Load test result

Under load from the generator in `loadtest/`, podinfo scaled from 2 to 8 pods. It returned to 2 after the traffic stopped.

## Repository structure

```
manifests/
  00-namespace.yaml
  01-configmap.yaml
  02-secret.yaml
  03-redis.yaml
  04-deployment.yaml
  05-hpa.yaml
  06-service-loadbalancer.yaml
  07-ingress-alb.yaml          # alternative to 06
loadtest/
  load-generator.yaml
```

## Running it

Requires the AWS CLI, `kubectl`, and `eksctl`.

```bash
# Create the cluster
eksctl create cluster --name demo-eks --region us-east-1 --nodes 3 --node-type t3.small

# Install metrics-server, which the HPA uses to read CPU
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Deploy the app
kubectl apply -f manifests/00-namespace.yaml
kubectl apply -f manifests/01-configmap.yaml
kubectl apply -f manifests/02-secret.yaml
kubectl apply -f manifests/03-redis.yaml
kubectl apply -f manifests/04-deployment.yaml
kubectl apply -f manifests/05-hpa.yaml
kubectl apply -f manifests/06-service-loadbalancer.yaml

# Get the public address
kubectl get svc podinfo-public -n app-prod
```

The ALB Ingress option also needs the [AWS Load Balancer Controller](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html).

To run the load test and watch the scaling:

```bash
kubectl apply -f loadtest/load-generator.yaml
kubectl get hpa podinfo -n app-prod --watch
kubectl delete -f loadtest/load-generator.yaml
```

To remove everything, including the billed AWS resources:

```bash
kubectl delete namespace app-prod
eksctl delete cluster --name demo-eks --region us-east-1
```

## Possible improvements

- HTTPS with ACM and the ALB Ingress
- Separate `app-dev` and `app-prod` namespaces
- A second service with path-based routing
- AWS Secrets Manager with External Secrets Operator in place of the plain Secret
