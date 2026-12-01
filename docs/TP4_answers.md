# TP4 - Kubernetes

## Team Members

- Smail MERSAD (`falconMer`)
- Hadj Aissa BASLIMANE (`hbaslimane`)
- Ahmed SEMAOUI (`SemaouiDev`)
- Aoumeur TIRICHINE (`aoumeurtiri`)

## Part A: A Cluster

We created the local `scoreboard` cluster with `kind create cluster --name scoreboard --config cluster/kind.yaml`. The single `scoreboard-control-plane` node became `Ready`, and the Kubernetes system Pods were running.

![Cluster node ready](images/tp4/a-cluster-nodes.png)
![Kubernetes system Pods](images/tp4/a-system-pods.png)

### Exercise 1

We identified three system Pods created by Kubernetes:

1. **`etcd-scoreboard-control-plane`:** Without etcd, the control plane cannot persist cluster state such as the definitions of Pods, Deployments and Services.
2. **`kube-apiserver-scoreboard-control-plane`:** Without the API server, `kubectl` and other components cannot read or change Kubernetes resources through the cluster API.
3. **`kube-scheduler-scoreboard-control-plane`:** Without the scheduler, newly created unscheduled Pods cannot be assigned to a node and remain pending.

## Part B: Deploy and Reach It

We deployed the existing public Lab 3 image, `ghcr.io/hbaslimane/devops-project:ea50d89e1d9ce4fedffb1a9a12a97acec92331b2`, using the committed Namespace, Deployment and NodePort Service. We created the `scoreboard-admin` Secret locally rather than placing its token in Git. The application reached `1/1 Running`, its EndpointSlice contained the application endpoint, and the baseline smoke test finished with `all good`.

### Exercise 2

**(a) How does a Service find its Pods?**

A Kubernetes Service uses a label selector to find Pods whose labels match. Kubernetes tracks the selected Pods and their readiness in EndpointSlices so the Service can direct traffic to eligible endpoints.

**(b) Why does it find no Pod now?**

We temporarily changed `k8s/service.yaml` from `app: scoreboard` to `app: scoreboard-v2`, while the application's Pod still had `app: scoreboard`. The mismatch left the Service with no matching endpoints; `kubectl get endpointslices` showed `ENDPOINTS <unset>`.

![Service selector mismatch and empty endpoints](images/tp4/b-selector-broken.png)

We restored `app: scoreboard`, reapplied the file, and observed the endpoint return at `10.244.0.5:8000` in our local cluster. `kubectl diff -f k8s/` returned exit code `0`, and our final end-to-end smoke test passed all 12 checks (`all good`). We did not commit the broken selector.

![Service selector and endpoints restored](images/tp4/b-selector-restored.png)

## Part C: Readiness Is Not Liveness

### Exercise 3

**(a) What happened after the invalid database path?**

We changed `DATABASE_URL` to `sqlite:////nonexistent/x.db`. The new Pod was `0/1 Running` with `RESTARTS 0`, because the HTTP process was alive but the database readiness check failed. The old Pod stayed `1/1 Running` and continued serving traffic during the Deployment's rolling update. The unready new Pod was not eligible for normal Service traffic.

![Database failure and Pod readiness](images/tp4/c-database-failure-01.png)

**(b) What was the restart count after two minutes?**

After we patched the liveness probe to call `/readyz`, the failing Pod showed **4 restarts at approximately 2 minutes** (`2m2s` in the captured output). It later reached **5 restarts** and showed `CrashLoopBackOff`.

![Liveness-probe restarts](images/tp4/c-liveness-restarts-01.png)

**(c) Explain both results and the probe endpoints.**

The **startup probe** calls `/healthz` to allow the application to finish starting. The original **liveness probe** also calls `/healthz` and checks whether the HTTP process is alive, while the **readiness probe** calls `/readyz` and checks database availability. With an unavailable database, readiness fails without restarting the process. After changing liveness to `/readyz`, Kubernetes restarts the container because it mistakenly treats a database failure as a process failure.

**(d) Why does the second configuration worsen the outage?**

Restarting the application cannot repair the invalid database path. Repeated restarts waste resources, disrupt the application process, and add recovery work while the dependency is still unavailable.

We reapplied `k8s/` to restore the configured probes and database path, verified the healthy Deployment, and obtained an empty `kubectl diff -f k8s/`.

## Part D: A Bad Release and a Rollback

### Exercise 4

**(a) Why did the smoke test pass during the bad release?**

We changed the Deployment's image tag to `does-not-exist`. The new Pod entered `ErrImagePull`, followed by `ImagePullBackOff`, because the image could not be downloaded. Kubernetes' **RollingUpdate** strategy kept the previous healthy Pod (`1/1 Running`) available, so the smoke test still completed successfully (`all good`, 12 successful checks in the screenshot).

![Failed image and healthy previous Pod](images/tp4/d-bad-image.png)
![Smoke test during the failed rollout](images/tp4/d-smoke-test.png)

**(b) What record does `rollout undo` leave?**

`kubectl rollout undo` creates another Deployment rollout revision in the cluster's rollout history; it does not create a Git commit or update the repository. We observed a successful rollback to the working Deployment. The team reported revision **9** after the rollback.

![Rollback and restored Deployment](images/tp4/d-rollback.png)

**(c) What does `k8s/deployment.yaml` say now?**

The Git file was unchanged and still specifies the valid image:

`ghcr.io/hbaslimane/devops-project:ea50d89e1d9ce4fedffb1a9a12a97acec92331b2`

After recovery, the Deployment was `1/1 Ready`, and the final manifest diff showed no differences.

## Part E: The Files Are the Truth

We scaled the live Deployment to two replicas with `kubectl scale`. Both replicas became ready (`2/2`), while the committed `k8s/deployment.yaml` still specified `replicas: 1`. `kubectl diff -f k8s/` exposed that configuration drift.

![Difference between live replicas and Git](images/tp4/e-diff-drift.png)

We chose the lab's second recovery option: reapply the committed manifests to return the Deployment to one replica. The Deployment returned to `1/1 Ready`, and `kubectl diff -f k8s/` produced no output.

![Reconciliation to one replica](images/tp4/e-reconciled.png)
![Empty final Kubernetes diff](images/tp4/e-final-diff.png)

### Exercise 5

**(a) Which of the four direct changes can a colleague see in Git?**

None of the four temporary imperative changes (`set env`, `patch`, `set image`, and `scale`) was committed to the repository. A colleague reading Git sees only the declared configuration, not these direct changes to the live cluster.

**(b) Name a tool that solves the problem, and explain how.**

**Argo CD** is a GitOps tool that compares the desired Kubernetes configuration stored in Git with the live cluster and can automatically reconcile differences.

## Final Verification

- `cluster/kind.yaml` and the three manifests in `k8s/` are committed on `main`.
- The `scoreboard-admin` Secret value is not stored in any committed file.
- The Service selector, probes, image and replica count were restored to the committed configuration after the experiments.
- The teams' final checks reported an empty `kubectl diff -f k8s/`.
- Screenshot evidence for Exercises 1–5 is linked above and stored under `docs/images/tp4/`.
