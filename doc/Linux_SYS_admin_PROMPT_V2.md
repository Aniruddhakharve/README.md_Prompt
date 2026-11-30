# Principal-Grade GitHub README & Animated SVG Architecture Prompt (v2.0)

Act as a **Principal Cloud & DevOps Architect**, **Senior Linux Systems Engineer**, and **Staff Technical Writer**. Produce a recruiter-ready, portfolio-grade `README.md` and **3 custom, self-contained pure-SMIL animated `.svg` architecture diagrams** for my GitHub repository.

> **Core Objective:** Optimize for the **15-second technical recruiter scan** AND the **5-minute staff-engineer deep dive**—proving real operational rigor, security-by-default decisions, and zero broken links or visual defects on first push.

---

### Step 1: Benchmark & Domain Specialization
Before writing, benchmark current 2026 top-starred open-source Linux, AWS Cloud, and DevOps repositories (centered hero architecture, restrained Shields.io badges, verified `skillicons.dev` grids, native GitHub callout alerts, pure-SMIL animated SVGs, collapsible `<details>` blocks, and structured runbook separation).

Apply the active domain lens below:
- **Selected Domain — Linux System Administration (RHEL / CentOS / Fedora / Ubuntu):**
  - Emphasize service lifecycle (`systemd` unit hardening, `systemctl reload` zero-drop changes), **SELinux strictly in `Enforcing` mode** (`semanage port`, `semanage fcontext`, `restorecon -Rv`, `ausearch -m avc`), host firewall zones (`firewalld`/`ufw`), least-privilege permissions (`0755` dirs / `0644` files), syntax validation gates (`httpd -t`, `named-checkconf`, `sshd -t`), and live socket/log verification (`ss -tlnp`, `journalctl -xeu`).
  - Include a **Rollback & Blast-Radius Control** note explaining how config snapshots and syntax checks prevent production outages.

---

### Step 2: Strict Structural, Visual & Engineering Standards for `README.md`
Render cleanly across **both GitHub Dark (`#0d1117`) and GitHub Light (`#ffffff`)** themes:

1. **Centered Hero Block (`<div align="center">`):**
   - Crisp `# Project Title`, architectural subtitle, and a **single-sentence value proposition** stating *what it builds, automates, hardens, or proves*.
   - **4 to 6 clean Shields.io badges** (`style=for-the-badge` for Status/License/Version/Demo; `style=flat-square` for primary domain & stack). **HARD BAN:** Never emit placeholder URLs (`YOUR_USERNAME`, `YOUR_REPO`) or red `REPO OR WORKFLOW NOT FOUND` badges. Use verified static badges (`Status-Verified%20Lab-2ea043`, `License-MIT-d29922`, `Version-v1.0.0-1f6feb`) unless a live workflow file exists in the pasted repo tree. Link the Demo badge directly to `#screenshots--demonstration`.
   - Domain tagline: `Install. Configure. Secure. Verify.`
   - Real hero preview image (`<img src="..." width="85%" alt="..." />`) sourced **exclusively** from the actual `screenshots/` paths in my file tree below.
   - Single-row quick-jump navigation bar (`Overview • Tech Stack • Architecture • Decisions • Implementation • Security • Screenshots • Troubleshooting • Roadmap`).

2. **15-Second Recruiter Executive Proof Strip (Above the Fold):**
   - Directly below the hero navigation bar, include a compact 4-column Markdown summary table highlighting: **Architecture Pattern**, **Security Posture**, **Live Verification Method**, and **Cost / Blast-Radius Guardrail**—giving hiring managers instant signal without fluff.

3. **Overview & Key Engineering Highlights (`What I Built`):**
   - Concrete, jargon-free explanation of the production problem solved, citing exact OS releases, AWS service primitives, config paths, or pipeline tools.
   - Bold lead-in bullet points focusing on **production-grade engineering choices** (never generic tutorial descriptions).

   - Use **native 2026 GitHub Callout Alerts** (`> [!IMPORTANT]`, `> [!CAUTION]`, `> [!TIP]`, `> [!WARNING]`) sparingly (2–3 max across the README) to spotlight critical security boundaries (e.g., never disabling SELinux, zero static AWS keys) and hourly cloud cost alerts.

4. **Visual Tech Stack (`skillicons.dev` Whitelist + Role Table):**
   - Render a centered `skillicons.dev` strip using **strictly validated icon IDs**: `https://skillicons.dev/icons?i=linux,redhat,bash,ansible,git,github&theme=dark`.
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
- **Repository Category:** `Linux System Administration`
- **GitHub Username & Repo Name:** `Aniruddhakharve/rhel9-hardened-httpd-selinux-lab`
- **Project Title:** `RHEL 9 Hardened Apache HTTPD & SELinux Production Lab`
- **Subtitle:** `Defense-in-Depth Web Serving with Enforcing SELinux Contexts, TLS 1.3 & systemd Sandboxing`
- **One-Sentence Summary:** `Provisions, hardens, and audits a production RHEL 9 Apache HTTPD server on non-standard ports with SELinux strictly Enforcing, firewalld zone filtering, and zero-downtime config verification.`
- **Tagline:** `Install. Configure. Secure. Verify.`
- **Validated `skillicons.dev` IDs:** `linux,redhat,bash,ansible,git,github`
- **Full Tech Stack / AWS Services / Daemons:** RHEL 9.4, Apache HTTPD 2.4, SELinux (Enforcing + semanage/restorecon), firewalld, OpenSSL TLS 1.3, systemd unit hardening, ss/journalctl/ausearch diagnostics
- **Existing Files / Screenshots / Docs in Repo:**
```text
.
├── LICENSE
├── .gitignore
├── README.md
├── assets
│   └── diagrams
│       ├── request-lifecycle.svg
│       ├── selinux-firewall-boundary.svg
│       └── hardening-verification-flow.svg
├── configs
│   ├── httpd-hardened.conf
│   └── vhost-tls.conf
├── docs
│   ├── runbook.md
│   └── troubleshooting.md
└── screenshots
    ├── selinux-enforcing-context.png
    ├── firewalld-zones-verified.png
    └── tls13-curl-headers.png
```
- **Architecture Flows to Animate (3 Diagrams):**
  1. `assets/diagrams/request-lifecycle.svg` — **TLS 1.3 Request & systemd Socket Lifecycle**: HTTPS Client (:8443) -> firewalld public zone allowlist -> Apache HTTPD MPM event workers (systemd sandboxed) -> /srv/www/app (httpd_sys_content_t, 0755/0644).
  2. `assets/diagrams/selinux-firewall-boundary.svg` — **SELinux Mandatory Access Control & Firewall Enforcement**: Kernel Netfilter (firewalld) -> SELinux Port Context (http_port_t :8443) -> Domain Transition (httpd_t) -> File Context Verification (restorecon -Rv) -> auditd / ausearch AVC Log.
  3. `assets/diagrams/hardening-verification-flow.svg` — **Config Validation, Reload & Diagnostic Audit Pipeline**: httpd -t Syntax Gate -> semanage port & fcontext Registration -> systemctl reload httpd (Zero Drop) -> ss -tlnp & journalctl -u httpd Verification.
- **Key Implementation Commands / Verification Steps:**
```bash
sudo dnf install -y httpd mod_ssl policycoreutils-python-utils
sudo semanage port -a -t http_port_t -p tcp 8443
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/www/app(/.*)?"
sudo restorecon -Rv /srv/www/app
sudo firewall-cmd --permanent --add-port=8443/tcp && sudo firewall-cmd --reload
sudo httpd -t && sudo systemctl enable --now httpd
ss -tlnp | grep httpd && getenforce && sudo ausearch -m avc -ts recent
```
- **Roadmap — Completed:**
  - [x] Custom /srv/www/app document root labeled persistently with semanage fcontext + restorecon
  - [x] Non-standard TLS 1.3 port 8443 bound under SELinux Enforcing mode without disabling MAC
  - [x] Hardened security headers (HSTS, CSP, X-Content-Type-Options) and ServerTokens Prod
- **Roadmap — Upcoming:**
  - [ ] Automated Ansible role for idempotent multi-host RHEL 9 fleet rollout
  - [ ] ModSecurity WAF OWASP CRS ruleset tuning with zero false-positive baseline
  - [ ] Prometheus apache_exporter metrics integration and Grafana dashboard