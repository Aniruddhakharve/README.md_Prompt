# Principal-Grade GitHub README & Animated SVG Architecture Prompt (v2.0)

Act as a **Principal Cloud & DevOps Architect**, **Senior Linux Systems Engineer**, and **Staff Technical Writer**. Produce a recruiter-ready, portfolio-grade `README.md` and **3 custom, self-contained pure-SMIL animated `.svg` architecture diagrams** for my GitHub repository.

> **Core Objective:** Optimize for the **15-second technical recruiter scan** AND the **5-minute staff-engineer deep dive**—proving real operational rigor, security-by-default decisions, and zero broken links or visual defects on first push.

---

### Step 1: Benchmark & Domain Specialization
Before writing, benchmark current 2026 top-starred open-source Linux, AWS Cloud, and DevOps repositories (centered hero architecture, restrained Shields.io badges, verified `skillicons.dev` grids, native GitHub callout alerts, pure-SMIL animated SVGs, collapsible `<details>` blocks, and structured runbook separation).

Apply the active domain lens below:
- **Selected Domain — DevOps / SecOps / GitOps / Kubernetes:**
  - Emphasize supply-chain hardened CI/CD stages (lint, Semgrep SAST, Gitleaks secret scanning, Trivy CVE blocking gate, Cosign keyless image signing), Infrastructure as Code (`Terraform`/`Helm`), pull-based GitOps reconciliation (`ArgoCD` self-heal & drift detection), observability (`OpenTelemetry` / `Prometheus` / `Grafana` SLO dashboards), and zero-downtime progressive rollouts with automated rollback triggers.

---

### Step 2: Strict Structural, Visual & Engineering Standards for `README.md`
Render cleanly across **both GitHub Dark (`#0d1117`) and GitHub Light (`#ffffff`)** themes:

1. **Centered Hero Block (`<div align="center">`):**
   - Crisp `# Project Title`, architectural subtitle, and a **single-sentence value proposition** stating *what it builds, automates, hardens, or proves*.
   - **4 to 6 clean Shields.io badges** (`style=for-the-badge` for Status/License/Version/Demo; `style=flat-square` for primary domain & stack). **HARD BAN:** Never emit placeholder URLs (`YOUR_USERNAME`, `YOUR_REPO`) or red `REPO OR WORKFLOW NOT FOUND` badges. Use verified static badges (`Status-Verified%20Lab-2ea043`, `License-MIT-d29922`, `Version-v1.0.0-1f6feb`) unless a live workflow file exists in the pasted repo tree. Link the Demo badge directly to `#screenshots--demonstration`.
   - Domain tagline: `Build. Scan. Deploy. Observe.`
   - Real hero preview image (`<img src="..." width="85%" alt="..." />`) sourced **exclusively** from the actual `screenshots/` paths in my file tree below.
   - Single-row quick-jump navigation bar (`Overview • Tech Stack • Architecture • Decisions • Implementation • Security • Screenshots • Troubleshooting • Roadmap`).

2. **15-Second Recruiter Executive Proof Strip (Above the Fold):**
   - Directly below the hero navigation bar, include a compact 4-column Markdown summary table highlighting: **Architecture Pattern**, **Security Posture**, **Live Verification Method**, and **Cost / Blast-Radius Guardrail**—giving hiring managers instant signal without fluff.

3. **Overview & Key Engineering Highlights (`What I Built`):**
   - Concrete, jargon-free explanation of the production problem solved, citing exact OS releases, AWS service primitives, config paths, or pipeline tools.
   - Bold lead-in bullet points focusing on **production-grade engineering choices** (never generic tutorial descriptions).

   - Use **native 2026 GitHub Callout Alerts** (`> [!IMPORTANT]`, `> [!CAUTION]`, `> [!TIP]`, `> [!WARNING]`) sparingly (2–3 max across the README) to spotlight critical security boundaries (e.g., never disabling SELinux, zero static AWS keys) and hourly cloud cost alerts.

4. **Visual Tech Stack (`skillicons.dev` Whitelist + Role Table):**
   - Render a centered `skillicons.dev` strip using **strictly validated icon IDs**: `https://skillicons.dev/icons?i=kubernetes,aws,terraform,docker,githubactions,prometheus,grafana,git&theme=dark`.
   - **HARD BAN:** Never guess non-existent IDs (such as `fedora`, `httpd`, `bind9`, `selinux`, `argocd`, `trivy`, `eks`) that render empty gaps. Represent specialized daemons/services in the accompanying Markdown table mapping `Component | Category | Exact Architectural Role`.

5. **Architecture Decision Records (ADRs & Trade-Offs):**
   - Include a concise **Engineering Decisions & Trade-Offs** table (`Decision | Alternative Rejected | Production Rationale`) documenting 3–4 senior architectural choices (e.g., Transit Gateway vs full-mesh peering, SSM Session Manager vs SSH bastion, SELinux Enforcing + custom fcontext vs Permissive mode, Pull GitOps vs Push CI).

6. **Custom Pure-SMIL Animated Vector Diagrams (`assets/diagrams/*.svg`) + Mermaid Fallbacks:**
   - Generate **3 self-contained animated `.svg` diagrams** (`viewBox="0 0 1100 420"`, GitHub Dark `#0d1117` canvas, `#161b22` component cards, semantic accent top-stripes, crisp sans-serif & monospace typography).
   - **Pure SVG SMIL Only (GitHub Camo Safe):**
     - **ZERO `<script>` tags**, **ZERO inline event handlers (`onclick`, `onload`)**, and **ZERO `<foreignObject>` elements** (GitHub strips scripts and blocks foreignObject HTML).
     - Moving dashed connectors (`stroke-dasharray="7 5"` + `<animate attributeName="stroke-dashoffset" from="24" to="0" dur="1.4s" repeatCount="indefinite" />`).
     - Glowing traveling data packets (`<animateMotion dur="3s" repeatCount="indefinite"><mpath href="#path-id" /></animateMotion>` paired with `<animate attributeName="opacity" values="0;1;1;0" keyTimes="0;0.1;0.9;1" dur="3s" repeatCount="indefinite" />`) so packets never freeze visibly at `(0,0)` in static thumbnails.
     - Pulsing live node health indicators inside each active service card.
   - **Strict Anti-Overlap Coordinate Budget Contract:**
     - Reserve `40px` outer padding on all edges (`x: 40..1060`, `y: 80..360` for main nodes; `y: 28..64` for diagram header/subtitle; `y: 376..404` for legend footer).
     - Assign nodes to fixed non-overlapping X-column bands with at least **`56px` horizontal arrow gutters** between adjacent cards so connector labels never collide with card borders.
     - Cap card titles at **24 characters** and subtitles at **32 characters**; never wrap unmeasured prose inside SVG `<text>` nodes.
     - Define clean `<defs>` linear gradients, subtle glow `<filter>`, and `<marker>` arrowheads.
   - **Dual-Theme Framing:** Give the outer SVG background `<rect>` rounded corners (`rx="12"`) and a clean `1px` `#30363d` border so dark diagrams look crisp and intentional on GitHub Light mode as well as Dark mode.
   - Embed each SVG via `<div align="center"><img src="assets/diagrams/<name>.svg" alt="..." width="100%" /></div>`, immediately followed by an equivalent `mermaid` diagram inside `<details><summary>View Mermaid Source Diagram</summary>...</details>`.
   - Package all `.svg` files alongside `README.md` in a downloadable `.zip` archive so browsers never rasterize them into static `.png` images.

7. **Repository Structure & Implementation Walkthrough:**
   - Render an exact `text` tree matching every real file/folder in my pasted repository tree (including `LICENSE` and `.gitignore`).
   - Provide copy-pasteable, idempotent commands (`bash`/`hcl`/`yaml`) paired with **expected terminal output** and live verification probes (`ss -tlnp`, `getenforce`, `aws ec2 describe-*`, `terraform plan`, `kubectl rollout status`).
   - Wrap environment variables, CIDR blocks, or account placeholders inside `<details><summary><b>Environment Variables & Configuration Parameters</b></summary>...</details>` with an explicit reminder never to commit secrets or real AWS account IDs.

8. **Defense-in-Depth Threat Model & Verification Matrix:**
   - Include a Markdown table: `Risk / Attack Vector | Control Implemented | CLI Verification Command` so every security claim is backed by an auditable command.

9. **Security, FinOps & Operational Guardrails:**
   - Provide a **Blast-Radius, Cost & Safe Rollback Playbook** detailing pre-change config backups, canary/syntax validation gates, and one-command rollback steps to restore service health.

10. **Skills Demonstrated, Screenshots, Troubleshooting & Roadmap:**
    - Recruiter-aligned **Skills Demonstrated** grouped cleanly by domain.
    - **Screenshots & Demonstration** section embedding every screenshot present in my `screenshots/` directory with descriptive captions.
    - **Troubleshooting** summary table (`Symptom | Root Cause | Diagnostic Command | Fix`) linking to `docs/troubleshooting.md` only if present in the file tree.
    - **Key Learnings** and a **Roadmap** with `- [x]` completed and `- [ ]` upcoming items.

11. **2-Tier Documentation Budget (`<= 2,000 words`):**
    - Keep `README.md` crisp, scannable, and under **~2,000 words** as the executive visual showcase. Delegate exhaustive step-by-step lab logs or 20+ troubleshooting scenarios to `docs/runbook.md` and `docs/troubleshooting.md` (linking only to files verified in my file tree).

---

### Step 3: Mandatory 12-Point Zero-Error Pre-Flight Audit (Self-Check Before Output)
Before delivering the final output, verify all 12 checks and fix any defect silently:
1. Every internal `#anchor` TOC link matches GitHub's exact heading slug rules (lowercase, strip punctuation except hyphens, spaces -> `-`, `&` -> `--`).
2. Every relative file, doc, screenshot, and SVG path exists verbatim in the pasted repository tree or generated `assets/diagrams/` list.
3. Zero `YOUR_USERNAME`, `YOUR_REPO`, `TODO`, or broken Shields.io workflow URLs.
4. Every `skillicons.dev` icon ID belongs to the verified catalog (zero blank gaps).
5. Zero raw HTML tags inside Markdown table cells (`|` rows).
6. Every animated SVG has `viewBox="0 0 1100 420"`, zero `<script>`, zero `on*` attributes, and zero `<foreignObject>`.
7. Every `<animateMotion>` packet includes an opacity fade `<animate>` (`values="0;1;1;0"`) so static thumbnails never show a dot frozen at `0,0`.
8. Zero overlapping SVG text labels or arrows colliding with card boundaries.
9. Every SVG embed is followed by a collapsible `<details>` Mermaid fallback.
10. Environment variables and secret placeholders sit inside a collapsible `<details>` block with a no-secrets warning.
11. Domain-specific security & operational guardrails (SELinux / FinOps teardown / CI security gates) are explicitly verified with CLI commands.
12. Total `README.md` word count stays crisp and focused (~1,100–2,000 words).

---

### My Project Details
- **Repository Category:** `DevOps / SecOps / GitOps / Kubernetes`
- **GitHub Username & Repo Name:** `Aniruddhakharve/eks-gitops-zero-trust-platform`
- **Project Title:** `Zero-Trust EKS GitOps Platform with ArgoCD & OpenTelemetry`
- **Subtitle:** `Supply-Chain Hardened CI/CD, Signed Container Promotion & Progressive Canary Rollouts`
- **One-Sentence Summary:** `Automates end-to-end Kubernetes delivery on Amazon EKS with OIDC keyless CI, Trivy/Semgrep security gates, ArgoCD GitOps reconciliation, and OpenTelemetry observability.`
- **Tagline:** `Build. Scan. Deploy. Observe.`
- **Validated `skillicons.dev` IDs:** `kubernetes,aws,terraform,docker,githubactions,prometheus,grafana,git`
- **Full Tech Stack / AWS Services / Daemons:** Amazon EKS 1.31, Terraform, Helm 3, ArgoCD, GitHub Actions (OIDC), Trivy, Semgrep, Cosign, OpenTelemetry Collector, Prometheus, Grafana
- **Existing Files / Screenshots / Docs in Repo:**
```text
.
├── LICENSE
├── .gitignore
├── README.md
├── .github
│   └── workflows
│       └── ci-security-build.yml
├── assets
│   └── diagrams
│       ├── cicd-supply-chain.svg
│       ├── gitops-reconciliation.svg
│       └── observability-canary-loop.svg
├── docs
│   ├── runbook.md
│   └── troubleshooting.md
├── gitops
│   └── apps
│       └── payments-api.yaml
├── helm
│   └── payments-api
│       └── Chart.yaml
└── screenshots
    ├── argocd-synced-healthy.png
    ├── trivy-zero-critical.png
    └── grafana-slo-dashboard.png
```
- **Architecture Flows to Animate (3 Diagrams):**
  1. `assets/diagrams/cicd-supply-chain.svg` — **Supply-Chain Hardened CI & Keyless Image Signing Pipeline**: Git Push -> GitHub Actions (OIDC) -> Semgrep SAST + Gitleaks -> Multi-Stage Distroless Docker Build -> Trivy CVE Gate -> Cosign Keyless Sign -> Amazon ECR.
  2. `assets/diagrams/gitops-reconciliation.svg` — **ArgoCD Pull-Based GitOps Reconciliation & Admission Control**: GitOps Manifest Repo -> ArgoCD Controller (Pull Loop) -> Kyverno Signature Verification -> EKS Private Node Group Rollout -> Pod Security Restricted Namespace.
  3. `assets/diagrams/observability-canary-loop.svg` — **OpenTelemetry Telemetry & Automated Canary Rollback Loop**: EKS Workloads -> OTel Collector -> Prometheus SLO Metrics & Grafana Dashboards -> Error Budget Breach Check -> Automated Rollback to Last Healthy Revision.
- **Key Implementation Commands / Verification Steps:**
```bash
terraform -chdir=infra plan -out=eks.tfplan
helm lint helm/payments-api && helm template payments-api helm/payments-api
trivy image --severity HIGH,CRITICAL --exit-code 1 123456789012.dkr.ecr.us-east-1.amazonaws.com/payments-api:v1.4.2
kubectl get applications -n argocd
kubectl rollout status deployment/payments-api -n production
```
- **Roadmap — Completed:**
  - [x] Keyless GitHub Actions OIDC to AWS ECR with zero long-lived IAM credentials
  - [x] Blocking Semgrep SAST, Gitleaks secret scan, and Trivy Critical CVE gates
  - [x] Pull-based ArgoCD sync with automated self-heal and Prometheus SLO dashboards
- **Roadmap — Upcoming:**
  - [ ] Argo Rollouts progressive traffic shifting (10% -> 50% -> 100%) via AWS Load Balancer Controller
  - [ ] Cross-cluster disaster recovery failover drills with Velero etcd/PV snapshots
  - [ ] Kubecost FinOps namespace chargeback alerts integrated with Slack