# TP05 - GitOps, Error Budgets and a Canary

**Project:** Scoreboard - DevOps Lab 5
**Repository:** https://github.com/hbaslimane/devops-project
**Deployment branch:** `deploy`
**Deployment PR:** [#26 - merged into `main`](https://github.com/hbaslimane/devops-project/pull/26)

| Team member | Responsibility |
| --- | --- |
| Hadj Aissa BASLIMANE (`hbaslimane`) | Part A - Argo CD and Exercise 1 |
| Ahmed SEMAOUI (`SemaouiDev`) | Part B - Self-healing and Exercise 2 |
| Aoumeur TIRICHINE (`aoumeurtiri`) | Part C - Error budget, Git rollback, and Exercises 3-4 |
| Smail MERSAD (`falconMer`) | Part D - Canary deployment, Exercise 5, and report integration |

## Part A - Install Argo CD and give it the cluster

We installed Argo CD in our existing kind cluster and configured the `scoreboard` Application in `cluster/argocd-app.yaml`. It reads the public repository's `deploy` branch, watches the `k8s` directory, and deploys resources into the `scoreboard` namespace. We enabled automatic synchronization with `prune: true` and `selfHeal: true`.

We committed the Application configuration as `6b47510` (`deploy: add the Argo CD application`). Argo CD reported **Synced / Healthy**.

![Argo CD successfully synchronized the Scoreboard application](images/tp5/a-argocd-synced.png)

### Exercise 1

**(a) In which direction does the connection go?**
The connection is initiated **outward from the cluster to GitHub**: Argo CD pulls the desired manifests from the public Git repository, then uses its in-cluster Kubernetes API access to reconcile the workloads. GitHub does not need to connect directly to our private kind cluster.

**(b) Compare the credentials with a GitHub Actions job that runs `kubectl apply`.**
Our pull-based Argo CD setup can read the public repository without a GitHub credential and authenticates to Kubernetes locally through its service account/RBAC permissions. A GitHub Actions job running `kubectl apply` would instead need Kubernetes API credentials (for example, a kubeconfig or token) and network access to that API. For a private local cluster, that could also require exposing the API or providing a trusted self-hosted runner with connectivity.

**(c) Which method has the smaller attack surface?**
The **Argo CD pull-based method** has the smaller external attack surface in this setup: we do not expose the private cluster API to GitHub-hosted runners or store cluster-administrator credentials in a GitHub Actions workflow. We still need to protect repository write access and Argo CD's Kubernetes permissions.

## Part B - Try to change the cluster by hand

We manually scaled `deploy/scoreboard` to five replicas with `kubectl`, waited 20 seconds, and checked the Deployment. Argo CD reconciled the manual change against the desired state stored in the `deploy` branch.

![Manual scaling to five replicas and the state after 20 seconds](images/tp5/b-scale-experiment.png)

![Deployment replica count after reconciliation](images/tp5/b-replica-count.png)

![Argo CD still reports Synced and Healthy](images/tp5/b-argocd-status.png)

### Exercise 2

**(a) How many replicas are there after 20 seconds?**
**One ready replica (`1/1`)**, as shown in our terminal output. One was the desired replica count at the time of this experiment; we later changed it to three for Part D.

**(b) Which setting causes this?**
`spec.syncPolicy.automated.selfHeal: true` in the Argo CD Application. It corrects out-of-band changes so the cluster matches the Git-defined configuration.

**(c) What does this mean for an engineer who repairs production by hand?**
A manual change made directly with `kubectl` may be temporary: Argo CD can overwrite it and restore the configuration from Git, even if the engineer intended to keep the emergency fix.

**(d) What must the engineer do instead?**
We must apply the lasting fix to the manifests in the `deploy` branch, commit and push it, and let Argo CD synchronize the approved desired state. For an urgent incident, any temporary suspension of reconciliation should be coordinated and followed by an equivalent Git change.

## Part C - Spend an error budget, then roll back with Git

We added `ERROR_RATE="0.2"` to `k8s/deployment.yaml` on `deploy` and pushed commit `c5924c6` (`deploy: inject 20% errors on /scoreboard`). After Argo CD deployed it, we sent 200 requests to `/scoreboard` and inspected the Prometheus metrics endpoint.

| Measurement | Observed value |
| --- | ---: |
| Successful requests (`200`) | 158 |
| Failed requests | 42 |
| Total requests in the test | 200 |
| Measured failure ratio | **21%** |

The `/metrics` output exposed `scoreboard_http_requests_total` with `route="/scoreboard"` and status labels `2xx` and `5xx`. The screenshot shows metric counter values of **159** for `2xx` and **42** for `5xx`; these counters are cumulative and need not exactly equal the separate 200-request test.

![Error-injection request counts and Prometheus metric](images/tp5/c-errors-metrics.png)

### Exercise 3

**(a) How many minutes of total failure does a 99.5% objective over 30 days allow?**
The allowed failure fraction is `1 - 0.995 = 0.005`, or **0.5%**. Thirty days contain `30 x 24 x 60 = 43,200` minutes. Assuming uniform request traffic, the equivalent budget of complete failure is:

`43,200 x 0.005 = 216 minutes = 3 hours 36 minutes`.

**(b) Give the measured error ratio and compare it with 0.2.**
We observed `42 / 200 = 0.21`, or **21%**. This is close to the configured `ERROR_RATE=0.2` (**20%**); a difference of one percentage point is reasonable for a sample of 200 requests.

**(c) At this ratio, how many hours would consume the entire monthly budget?**
At a sustained 21% error ratio and assuming steady request traffic, we would consume a 216-minute full-outage-equivalent budget in:

`216 / 0.21 = 1,028.57 minutes = approximately 17.14 hours`.

**(d) Write a Prometheus alert expression for the objective, using the observed metric.**
The following expression alerts when fewer than 99.5% of `/scoreboard` requests were successful over the preceding 30 days:

```promql
1 - (
  sum(increase(scoreboard_http_requests_total{route="/scoreboard",status="2xx"}[30d]))
  /
  sum(increase(scoreboard_http_requests_total{route="/scoreboard"}[30d]))
) > 0.005
```

This is a proposed alert expression based on the observed metric; it requires Prometheus to retain enough data for the 30-day evaluation window.

### Git rollback and recovery

We executed `git revert --no-edit HEAD`, creating commit `6b002fa` to reverse the error injection while preserving its original commit in history. After pushing and refreshing Argo CD, `ERROR_RATE` was absent, the Application was **Synced / Healthy**, and a repeat test returned **200 successful requests and zero failures**.

![Revert commit, removal of ERROR_RATE, healthy application, and successful recovery test](images/tp5/c-revert-recovery.png)

### Exercise 4

**(a) What record does `git revert` leave compared with `kubectl rollout undo`?**
`git revert` creates a new, auditable Git commit that reverses the earlier change. Both the faulty commit (`c5924c6`) and its revert (`6b002fa`) remain visible in the repository history, and Argo CD can deploy the resulting desired state. `kubectl rollout undo` changes the live Deployment to a previous Kubernetes revision and is reflected in Kubernetes rollout history/events, but it does **not** update the Git repository.

**(b) What happens if someone runs `kubectl apply -f k8s/` from `main` one minute later?**
The command applies whatever manifests are currently in `main`, potentially introducing a temporary difference from the `deploy` branch monitored by Argo CD. If both branches define the same Deployment (as they did after our rollback at that stage), no meaningful change is expected. If they differ, Argo CD's `selfHeal` will reconcile the cluster back to **`deploy`**, not preserve the manual apply. This is why Git rollback is durable in a GitOps workflow, whereas a `kubectl rollout undo` alone can be reversed by the controller.

## Part D - A canary that we can recognise

We created `k8s/deployment-canary.yaml` with a new Deployment named `scoreboard-canary`, one replica, `track: canary` on its selector and Pod labels, and `SCORING_MODE=static`. We kept `app: scoreboard` so the existing Service could select both stable and canary Pods. We set the original stable Deployment to **three replicas** and pushed commit `0a7aef9` (`deploy: canary with static scoring`).

Argo CD successfully deployed **three stable Pods and one canary Pod**. We then sent 20 requests to `/version` and counted the returned scoring modes.

![Four running Pods and the measured canary traffic counts](images/tp5/d-canary-traffic.png)

### Exercise 5

**(a) How were the 20 answers distributed?**
We observed **16 `decay`** responses and **4 `static`** responses, i.e. **80% stable** and **20% canary**.

**(b) What decided this ratio?**
The Kubernetes Service selects Pods bearing `app: scoreboard`, including both Deployments. With three stable Pods and one canary Pod, roughly **75% stable / 25% canary** traffic is expected when endpoints receive similar shares of requests. Our 80% / 20% sample is consistent with normal variation across only 20 requests; Kubernetes does not guarantee an exact percentage for such a small sample.

**(c) What change would send about 10% of traffic to the canary?**
With equal traffic distribution per ready Pod, we could retain **one canary replica** and increase the stable Deployment to **nine replicas**. The canary would then be one of ten eligible Pods, giving approximately `1 / (9 + 1) = 10%` of traffic. This is an approximate replica-based approach, not an exact weighted routing guarantee.

**(d) Why use `git rm` instead of `kubectl delete`?**
`git rm k8s/deployment-canary.yaml` removes the canary from the **Git source of truth**. Once we commit and push, Argo CD's `prune: true` deletes the corresponding Deployment and its Pods. A direct `kubectl delete` would only change the live cluster; while the manifest remained in Git, Argo CD could recreate the canary.

**(e) What metric and rule could automate the canary decision?**
We would compare the **HTTP 5xx error rate** of canary traffic against stable traffic, using `scoreboard_http_requests_total` grouped by deployment/track. For example, after a sufficient sample over five minutes, automatically **reject the canary if its 5xx percentage is more than one percentage point above the stable percentage**; otherwise, consider promotion if it remains healthy. Per-track labeling or separate per-Pod Prometheus series would be needed to distinguish the two versions; the current screenshot alone does not establish that the metric is already separated by track. This is a proposed decision rule, not an automated analysis we executed.

### Canary rejection and automatic pruning

We removed the canary manifest with `git rm`, committed `c938229` (`deploy: reject the canary`), and pushed to `deploy`. Argo CD removed the canary Deployment automatically. Our final verification showed **three running stable Pods, no canary Pod, and Argo CD Synced / Healthy**.

![Canary rejection, Git push, remaining stable Pods, and Argo CD synchronization](images/tp5/d-canary-pruned.png)

## Final state and submission

We preserved the full GitOps history in `deploy`: Argo CD installation (`6b47510`), error injection (`c5924c6`), revert (`6b002fa`), canary deployment (`0a7aef9`), and canary rejection (`c938229`). We merged these changes into the protected `main` branch through [Pull Request #26](https://github.com/hbaslimane/devops-project/pull/26) without deleting `deploy`, which Argo CD continues to monitor.

Our final declared application state is **three stable replicas**, with **no injected errors** and **no canary Deployment**. The screenshots above document the experiments and recovery checks performed by the team.
