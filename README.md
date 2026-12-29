# Industry Project: Deploy a Scalable Microservice on Amazon EKS

**Level:** Intermediate · **Time:** 3-5 hours · **Cloud:** AWS (Amazon EKS)

You are the DevOps engineer for a small product team. Your job is to take a
containerized microservice and run it **the way real companies do** on managed
Kubernetes: with a cache tier, externalized config, secrets, health checks,
resource limits, autoscaling, and a public URL behind a load balancer.

This is a portfolio project. When you finish, you will have a GitHub repo and
screenshots you can put on your **CV and LinkedIn**.

---

## What you will build

```
                   Internet
                      |
             AWS Load Balancer        <-- Service (LoadBalancer) or ALB Ingress
                      |
             +------------------+
             |  podinfo (web)   |  x2-10 pods, auto-scaled by CPU (HPA)
             |  config + secret |
             +------------------+
                      |
             +------------------+
             |   Redis (cache)  |  1 pod
             +------------------+

           All inside the "app-prod" namespace on Amazon EKS
```

**App:** `podinfo` - a real, widely-used demo microservice (health endpoints,
metrics, cache support). **Cache:** Redis.

---

## Architecture note

A visitor opens the public URL, and an AWS Network Load Balancer forwards the
request to one of the podinfo pods running on a 3-node Amazon EKS cluster.
Podinfo gets its greeting and color from a ConfigMap and its token from a Secret,
and connects to Redis, its cache tier, through an internal Service named `redis`.
Kubernetes uses liveness and readiness probes to restart unhealthy pods and to
send traffic only to ready ones. The HPA targets 50% average CPU: in my load test
it scaled podinfo from 2 to 8 pods, then back to 2 after the traffic stopped.

---

## Skills this project proves (put these on your CV)

- Running workloads on **Amazon EKS** (managed Kubernetes)
- **Deployments, Services, Namespaces**
- **ConfigMaps and Secrets** (externalized configuration)
- **Liveness and readiness probes** (self-healing)
- **Resource requests and limits**
- **Horizontal Pod Autoscaler (HPA)** - scaling under load
- Exposing apps with an **AWS Load Balancer / ALB Ingress**

---

## Prerequisites

1. An AWS account and the **AWS CLI** configured (`aws configure`).
2. **kubectl** and **eksctl** installed.
3. A running **EKS cluster**. If you don't have one:
   ```
   eksctl create cluster --name demo-eks --region us-east-1 --nodes 2 --node-type t3.small
   ```
4. **metrics-server** (needed for the HPA to read CPU):
   ```
   kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
   ```

---

## Steps

### 1. Deploy the core app
Apply the manifests in order:
```
kubectl apply -f manifests/00-namespace.yaml
kubectl apply -f manifests/01-configmap.yaml
kubectl apply -f manifests/02-secret.yaml
kubectl apply -f manifests/03-redis.yaml
kubectl apply -f manifests/04-deployment.yaml
kubectl apply -f manifests/05-hpa.yaml
```

Check everything is healthy:
```
kubectl get pods -n app-prod
kubectl get svc,hpa -n app-prod
```
**Expected:** redis and 2 podinfo pods all `Running` and `READY 1/1`.

### 2. Expose it to the internet (pick ONE)

**Option A - simple (recommended to start):**
```
kubectl apply -f manifests/06-service-loadbalancer.yaml
kubectl get svc podinfo-public -n app-prod
```
Wait 2-3 minutes for the `EXTERNAL-IP` (an AWS DNS name) to appear, then open
`http://<EXTERNAL-IP>` in your browser. You should see the podinfo page with
your greeting and color from the ConfigMap.

**Option B - advanced (the real industry setup):**
Install the AWS Load Balancer Controller first
(https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html),
then:
```
kubectl apply -f manifests/07-ingress-alb.yaml
kubectl get ingress -n app-prod
```
Open the ALB address it shows. Use this one if you want the stronger CV line.

### 3. Prove autoscaling works
In one terminal, watch the autoscaler:
```
kubectl get hpa podinfo -n app-prod --watch
```
In another terminal, start the load test:
```
kubectl apply -f loadtest/load-generator.yaml
```
**Expected:** within 1-3 minutes CPU rises above 50% and `REPLICAS` climbs from
2 toward 10. **Take a screenshot of this** - it is the best proof of your work.

Stop and clean up the load test:
```
kubectl delete -f loadtest/load-generator.yaml
```
A few minutes after traffic stops, the HPA scales back down.

### 4. Change config without rebuilding
Edit `manifests/01-configmap.yaml` (change the greeting), then:
```
kubectl apply -f manifests/01-configmap.yaml
kubectl rollout restart deployment/podinfo -n app-prod
```
Refresh the page - the message changes. This shows config is separate from code.

---

## Done when (acceptance criteria)

- [ ] redis + 2 podinfo pods Running in the `app-prod` namespace
- [ ] App opens on a public load balancer URL
- [ ] Greeting/color on the page come from the ConfigMap
- [ ] HPA scales podinfo up under load and back down after
- [ ] All of it lives in a GitHub repo with this README

---

## What to submit

1. **GitHub repo** with all manifests and the README.
2. **3 screenshots:** pods running, the live app in a browser, HPA scaling up.
3. A short **architecture note** (3-4 lines) in the README describing the flow.

---

## Put it on LinkedIn and your CV

**CV bullet (example):**
> Deployed a 2-tier microservice (app + Redis cache) on **Amazon EKS** with
> externalized config/secrets, health probes, resource limits and a
> **Horizontal Pod Autoscaler** (2->10 pods), exposed via an AWS load balancer.

**LinkedIn post (example):**
> Just shipped a hands-on **Amazon EKS** project. I deployed a microservice with
> a Redis cache, moved all config into ConfigMaps/Secrets, added liveness &
> readiness probes, set CPU-based autoscaling, and exposed it through an AWS load
> balancer. Then I load-tested it and watched Kubernetes scale from 2 to 8 pods
> automatically.
>
> Repo + screenshots in the comments. #Kubernetes #AWS #EKS #DevOps

---

## Clean up (avoid AWS charges!)

```
kubectl delete namespace app-prod
eksctl delete cluster --name demo-eks --region us-east-1
```

---

## Stretch goals (extra credit)

- Add HTTPS with ACM + the ALB Ingress.
- Split into `app-dev` and `app-prod` namespaces.
- Add a second service and route by path on the Ingress.
- Replace the plain Secret with AWS Secrets Manager + External Secrets Operator.
