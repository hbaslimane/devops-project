# TP06 - Supply Chain and Measurement

**Project:** Scoreboard - DevOps Lab 6\
**Repository:** https://github.com/hbaslimane/devops-project\
**Attested build commit:** `7a829770d8bf4c724a0e441775495277367ff943`\
**Deployment branch:** `deploy`\
**Digest-pinning commit:** [`02fb65574ae9e5717c595c66329b342d183238d3`](https://github.com/hbaslimane/devops-project/commit/02fb65574ae9e5717c595c66329b342d183238d3)

| Team member | Responsibility |
| --- | --- |
| Hadj Aissa BASLIMANE (`hbaslimane`) | Parts A and B - SBOM, vulnerability scan, Exercises 1-2 |
| Aoumeur TIRICHINE (`aoumeurtiri`) | Part C - Build attestation, Exercise 3 |
| Smail MERSAD (`falconMer`) | Part D - Digest-pinned GitOps deployment, Exercise 4; report integration |
| Ahmed SEMAOUI (`SemaouiDev`) | Part E - DORA measurements, Exercise 5 |

## Preparation - Identify the image

We worked with our existing public repository, its GitHub Actions CI pipeline, the GHCR image, and the `scoreboard` kind cluster. For the final analysis, we used the image created after merging the attestation change into `main`, rather than the preliminary image scanned before Part C.

```text
IMG=ghcr.io/hbaslimane/devops-project:7a829770d8bf4c724a0e441775495277367ff943
Image digest: sha256:85c074350ad316e28c9af3b6557d2262f06438edf5dcc6715f19de639116f0bb
```

The image tag uses the full Git commit SHA. The digest identifies the image artifact we scanned, verified, and subsequently deployed. Hadj Aissa's first scan of `a2fcd631...` was a baseline; all final Part A and B counts below come from the **attested** `7a829770...` image.

## Part A - What is in the image

We used Syft to inventory the image and export an SPDX 2.3 software bill of materials (SBOM) as `sbom.spdx.json`. We counted the entries in the SPDX document, examined Syft's package types, and compared them with the nonempty, non-comment entries in `requirements.txt`.

```bash
syft scan "$IMG" -o spdx-json=sbom.spdx.json
jq '.packages | length' sbom.spdx.json
syft scan "$IMG" -o json | jq -r '.artifacts[].type' | sort | uniq -c
grep -cvE '^\s*(#|$)' requirements.txt
```

![SBOM, package types, declared requirements, and attested image digest](images/tp6/a-sbom-packages.png)

### Exercise 1

**(a) Give the three numbers.**

| Measurement | Actual result |
| --- | ---: |
| SPDX `packages` entries | **126** |
| Syft cataloged types | **87 `deb`, 25 `python`, 13 `binary`** |
| Direct requirements declared in `requirements.txt` | **7** |

The 126 SPDX entries consist of **125 cataloged components** (87 + 25 + 13) and **one image-root entry** named `ghcr.io/hbaslimane/devops-project`. The root entry is not another installed dependency. We independently validated the exported file using Python JSON parsing and obtained these same totals.

**(b) Why does the SBOM contain more packages than `requirements.txt`? Separate Python and operating-system packages.**

`requirements.txt` records only the **seven directly declared Python dependencies**. Installing them also brings in transitive Python dependencies, and the final image includes other installed Python distributions, including the packaged Scoreboard application and tooling. Syft found **25 Python entries** in total; these should not all be described as transitive dependencies.

The **87 Debian (`deb`) packages** belong to the operating-system/base-image environment and are outside the Python requirements file. Syft also found **13 binary artifacts**. Therefore, the SBOM provides a broader inventory of the actual built image, not merely the list of Python packages that we explicitly requested.

**(c) Which group could the Lab 2 `pip-audit` gate see?**

The `pip-audit` gate audits **Python package dependencies**, not the Debian OS package inventory or miscellaneous binaries. Because our CI command is `pip-audit -r requirements.txt`, it resolves and audits the Python dependency set represented by that file, including applicable transitive dependencies. It does **not** independently cover the 87 Debian packages or 13 binaries cataloged by Syft.

## Part B - Scan the list

We used Grype to scan the saved SBOM for vulnerabilities **with known fixes** and then repeated the scan with a HIGH-severity failure threshold:

```bash
grype sbom:./sbom.spdx.json --only-fixed
grype sbom:./sbom.spdx.json --only-fixed --fail-on high; echo "exit=$?"
```

Hadj Aissa used **Grype 0.120.1** with a valid vulnerability database built on **December 10, 2026**. The database was imported manually because the scanning WSL environment had a networking limitation. The following results are from the final SBOM for the attested image.

| Severity | Fixable finding rows |
| --- | ---: |
| Critical | **0** |
| High | **31** |
| Medium | 42 |
| Low | 9 |
| Negligible | 2 |
| **Total fixable rows** | **84** |

The HIGH rows represented **11 distinct CVE identifiers** in our recorded breakdown: nine associated with OpenSSL and two with glibc. A single CVE can produce multiple finding rows when it matches more than one package. The threshold command returned **`exit=2`**, consistent with HIGH findings being present; this was the expected outcome of the exercise's vulnerability gate, not a successful clean security scan.

![Grype fixable vulnerability results, threshold exit code, and database status](images/tp6/b-grype-scan.png)

### Exercise 2

**(a) Compare the HIGH and CRITICAL findings with Trivy from Lab 3.**

| Scanner and scope | HIGH | CRITICAL |
| --- | ---: | ---: |
| TP06 Grype, final attested image, `--only-fixed` | **31 finding rows** | **0** |
| TP03 Trivy, previously recorded image scan | **2 findings** | **0** |

Our TP03 Trivy results identified two HIGH findings involving `zlib1g`, whereas the TP06 Grype scan identified multiple HIGH rows associated with OpenSSL and glibc. This is **not a like-for-like scanner benchmark**: the image build, vulnerability database publication dates, advisory coverage, matching rules, and the `--only-fixed` filter may differ. The 31 Grype rows also must not be confused with 31 distinct vulnerabilities.

**(b) Give one reason why two scanners can disagree about the same image.**

Scanners can use **different vulnerability advisory databases and package-matching rules**. For example, Grype may identify a Python interpreter or a library through CPE matching against NVD advisories while another scanner relies more heavily on operating-system vendor package advisories. They can also differ in severity classification, fix availability, and when their databases were updated. Consequently, different results do not automatically mean one scanner is wrong.

**(c) Why keep `sbom.spdx.json` when a new advisory appears months later?**

The SBOM preserves a snapshot of the **packages and versions present in the built image**. When a new CVE is disclosed, we can rescan that saved inventory with an updated vulnerability database without rebuilding the original image or relying on a mutable tag. This makes retrospective impact analysis and historical traceability easier. The assessment is limited to components the SBOM actually captured.

## Part C - Prove where the image comes from

We updated the `image` job in `.github/workflows/ci.yml` to retain `contents: read` and `packages: write` and grant `id-token: write` and `attestations: write`. Immediately after the image push step, we added `actions/attest@v4` with the build step's image name and pushed digest, and `push-to-registry: true`.

We merged the change through [Pull Request #28](https://github.com/hbaslimane/devops-project/pull/28). The subsequent [GitHub Actions run on `main`](https://github.com/hbaslimane/devops-project/actions/runs/48846294209) completed successfully, including the `verify`, `image`, and `actions/attest@v4` steps. The attestation was created for the image digest `sha256:85c074350ad316e28c9af3b6557d2262f06438edf5dcc6715f19de639116f0bb`.

![Successful GitHub Actions image build and attestation step](images/tp6/c-image-job.png)

We then ran the two verification commands specified by the lab:

```bash
gh attestation verify "oci://$IMG" -R hbaslimane/devops-project; echo "exit=$?"
gh attestation verify oci://docker.io/library/nginx:latest -R hbaslimane/devops-project; echo "exit=$?"
```

| Subject | Actual result |
| --- | --- |
| Our GHCR image | **Verification succeeded; `exit=0`**; one SLSA provenance v1 attestation matched |
| `docker.io/library/nginx:latest` using **our repository** for verification | **No matching attestation retrieved**; GitHub API returned HTTP 404; `exit=1` |

The negative test demonstrates that the nginx image does **not** have a matching attestation discoverable under `hbaslimane/devops-project` for this verification request. It does not prove that nginx is unsafe or has no attestations from any other publisher.

![Successful provenance verification for our image and negative nginx control](images/tp6/c-attestation-verify.png)

### Exercise 3

**(a) What does the successful attestation prove about the image?**

Verification linked the **subject image and its SHA-256 digest** to the GitHub repository `hbaslimane/devops-project`, the build/signer workflow `.github/workflows/ci.yml@refs/heads/main`, and the identity used by GitHub Actions. The green run and the image's SHA tag also identify the associated **source commit `7a829770d8bf4c724a0e441775495277367ff943`**. The provenance and signature allow us to validate the image's recorded build origin; they do not substitute for reviewing the actual source, workflow, and dependencies.

**(b) Name one thing it does not prove.**

An attestation **does not prove that the application or its dependencies are secure or free of vulnerabilities**. Our Grype scan still found 31 fixable HIGH finding rows in the attested image. Provenance provides origin and build traceability, not a guarantee of harmless behavior.

**(c) Why did we not store a signing key? Explain `id-token: write`.**

The `id-token: write` permission lets the job request a **short-lived GitHub OIDC identity token** bound to that workflow execution. The attestation/signing flow uses this identity with Sigstore's keyless signing infrastructure and an ephemeral signing certificate. Thus, our workflow does not need a persistent private signing key stored as a repository secret. We still need to trust and secure the workflow, GitHub permissions, and relevant signing/verification infrastructure.

## Part D - Deploy exactly this image

We independently pulled the attested image and checked its registry digest before changing the Kubernetes manifest:

```bash
docker pull "$IMG"
docker inspect --format '{{index .RepoDigests 0}}' "$IMG"
```

Docker returned:

```text
ghcr.io/hbaslimane/devops-project@sha256:85c074350ad316e28c9af3b6557d2262f06438edf5dcc6715f19de639116f0bb
```

We switched to the existing `deploy` branch, fast-forward synchronized it, and changed **only** the `image:` field in `k8s/deployment.yaml` from the previous SHA-tagged image to this exact `@sha256:` digest. We checked that the Git diff contained just the image-reference substitution, then committed and pushed:

```text
02fb65574ae9e5717c595c66329b342d183238d3 deploy: pin the attested image by digest
```

Argo CD reconciles the `scoreboard` Application from the `deploy` branch. We refreshed the Application and verified the rollout with `kubectl -n scoreboard rollout status deploy/scoreboard`. Kubernetes reported **`deployment "scoreboard" successfully rolled out`**.

Our final live checks confirmed:

| Check | Observed result |
| --- | --- |
| Local and remote `deploy` HEAD | Both `02fb65574ae9e5717c595c66329b342d183238d3` |
| Argo CD | **Synced / Healthy** |
| Pods | **Three Running, all 1/1 Ready, zero restarts** |
| Live Deployment image | `ghcr.io/hbaslimane/devops-project@sha256:85c074350ad316e28c9af3b6557d2262f06438edf5dcc6715f19de639116f0bb` |
| `GET /version` | `"commit":"7a829770d8bf4c724a0e441775495277367ff943"` |

The `/version` endpoint also reported version `1.0.0` and scoring mode `decay`. The reported commit matches the attested build, providing runtime evidence that the intended application version is serving traffic.

![Pushed digest-pinning commit, healthy Argo CD, ready Pods, live image, and version endpoint](images/tp6/d-digest-rollout.png)

### Exercise 4

**(a) What does a digest add beyond a Git-commit tag, and who can change what the name points to?**

A SHA-like **tag** is more informative than `latest`, but a registry maintainer with permission to push or retag images can still **change the image that a tag points to**. A digest is a **content-addressed reference**: if the referenced image manifest changes, its digest changes too. Pinning `@sha256:...` therefore prevents a later retag from silently redirecting our deployment to another image. Our Kubernetes manifest references the exact artifact covered by the attestation, subject to the registry still making it available.

**(b) How do we keep a digest-only manifest readable to a person?**

We can document the corresponding **Git commit SHA, image version, and attestation/CI run link** in a manifest comment or Kubernetes annotations (for example `app.kubernetes.io/version` and an application-specific source-commit annotation). In this exercise we kept the manifest change minimal and used the commit message, GitHub Actions run, and `/version` endpoint to provide human-readable traceability. We **did not add such an annotation** during this deployment.

## Part E - Measure your team

We examined the `deploy` history and recent successful/unsuccessful `main` workflow outcomes using the commands from the lab sheet. Ahmed collected the evidence using a local `teammate/deploy` reference that contained our latest digest-pinning commit; our final report treats it as a **Git history observation**, not an audited list of actual production deployments.

```bash
git fetch origin
git log origin/deploy --grep='^deploy:' --format='%ad' --date=short | sort | uniq -c
git log origin/deploy --format='%ad %s' --date=iso | grep -E 'deploy:|Revert '
gh run list --workflow=ci.yml --branch=main --limit 50 \
  --json conclusion --jq '.[].conclusion' | sort | uniq -c
```

The recorded `deploy:` commit counts for **December 6-12, 2026** were:

| Date | `deploy:` commits |
| --- | ---: |
| December 6 | 2 |
| December 7 | 2 |
| December 12 | 1 |
| **Total** | **5** |

The displayed history also contained two `Revert` entries (December 4 and December 6), including the deliberate TP05 error-injection rollback. The CI query returned **22 `success` conclusions** in the selected recent `main` runs. Successful CI jobs are **not** equivalent to successful Kubernetes deployments.

![GitOps commit counts, deployment/revert history, and GitHub Actions outcomes](images/tp6/e-dora-history.png)

### Exercise 5

**(a) Give the four DORA numbers, their sources, and the assumptions.**

| DORA metric | Result supported by our evidence | Source and assumption |
| --- | --- | --- |
| **Deployment frequency** | **5 `deploy:` commits in 7 calendar days**, approximately **5 commit events/week** (0.71/day). **Actual successful deployment frequency: not verified.** | `git log origin/deploy --grep='^deploy:'` plus date grouping. Assumes each relevant commit represents a deployment attempt; we have not matched all five to successful rollout timestamps. |
| **Lead time for changes** | **Not honestly measurable (N/A)**. | We lack a reliable mapping from each code change's starting/merge time to its successful deployment time. Commit dates alone do not establish this. |
| **Change failure rate** | **Not honestly measurable (N/A)**. | We lack a verified count of successful production deployments and the subset causing incidents or requiring remediation. The TP05 20% error injection was a controlled experiment, not automatically a production failure. |
| **Time to restore service** | **Not honestly measurable (N/A)**. | A `Revert` Git commit timestamp is not the incident-start time and does not establish when users actually regained healthy service. |

**(b) Which metrics cannot we honestly measure, and what should we have recorded?**

We can calculate a **Git-commit-based deployment-frequency proxy**, but not verified deployment frequency or the other three numeric DORA metrics from this history alone. To measure them faithfully, we should record:

- **Deployment frequency:** every actual rollout, environment, start/end time, outcome, and image/commit SHA.
- **Lead time:** when each change was introduced or merged and when the corresponding build was successfully deployed to the target environment, with a change-to-deployment mapping.
- **Change failure rate:** successful deployment count, linked incidents, failed changes, and remediation/rollback events with a consistent definition of a change-related failure.
- **Time to restore:** actual incident detection/start time and confirmed service-recovery time, ideally from monitoring and incident records rather than Git commits alone.

The observed **22 successful CI conclusions** provide context about pipeline outcomes but do not fill the missing production deployment or incident records.

**(c) Name two ways a team could deploy more often and make the software worse.**

1. **Bypass release safeguards.** Skipping tests, dependency audits, secret scans, or code review to reduce CI time can increase the rate of defective or vulnerable changes reaching users.
2. **Ship without adequate rollout controls.** Increasing release frequency without sufficient staging validation, observability, canary checks, or a tested rollback procedure can expose users to more failures and extend recovery when a change goes wrong.

## Final state and hand-in

We completed the lab's chain of evidence: **Syft SBOM -> Grype scan -> GitHub Actions provenance attestation -> digest-pinned Argo CD deployment -> Git/CI measurement**. The final SBOM was generated from the attested image, and the digest in the Deployment matches both the attestation subject and the image we inspected locally.

| Teacher-required artifact | Final location or evidence |
| --- | --- |
| Saved SPDX SBOM | [`sbom.spdx.json`](../sbom.spdx.json) at repository root |
| Attestation-producing image job | [`.github/workflows/ci.yml`](../.github/workflows/ci.yml), [PR #28](https://github.com/hbaslimane/devops-project/pull/28) and successful [Actions run](https://github.com/hbaslimane/devops-project/actions/runs/48846294209) |
| Attestation verification output | [Positive and negative verification screenshot](images/tp6/c-attestation-verify.png) |
| Digest-pinned Kubernetes manifest | [`k8s/deployment.yaml` on `deploy`](https://github.com/hbaslimane/devops-project/blob/deploy/k8s/deployment.yaml) at commit [`02fb6557...`](https://github.com/hbaslimane/devops-project/commit/02fb65574ae9e5717c595c66329b342d183238d3) |
| Exercises 1-5 | This `docs/TP6_answers.md` report with six evidence screenshots |

**Scope and evidence limits:** Our vulnerability numbers reflect the specified Grype database and `--only-fixed` filter; they are not a declaration that the image is vulnerability-free. Our deployment observations describe the local kind environment. DORA values beyond the Git-history frequency proxy are intentionally not fabricated.
