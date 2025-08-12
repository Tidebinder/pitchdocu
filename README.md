# Tidebinder

**Lightning payments infrastructure for businesses — self‑custody, instant settlement, automated**

> Developer‑first overview for prospective co‑founders and early engineers. All ideas are directional and meant to be reshaped by the new core team.

---

## Status: What exists vs. missing

**What exists (MVP)**

* Per‑tenant **Contabo** VPS instances running **LNbits** as the wallet engine.
* **Breez SDK + CLN + Greenlight** for node/channel state.
* **Validating Lightning Signer (VLS)** colocated in the same environment.
* Paying **alpha users** live on the MVP.
* Manual provisioning and manual upgrades (scripted pieces exist).

**Missing (not started)**

* Cloud **control plane** / fleet automation.
* **Tenant Console** & **Admin Console**.
* **Provisioning API**, **Billing API**, usage metering.
* Fleet **observability** (Prometheus/Grafana/logs/alerts).
* **Backups & Recovery** with envelope encryption and **Shamir Secret Sharing (SSS)**.
* Strong **compute isolation** (Kata/Firecracker) and signer isolation beyond MVP colocation.
* Enclave/HSM path for **Conductor**.

**Pricing**

* **Current** standard plan **€21/mo**; existing alpha users **€9/mo** (grandfathered).
* **Conductor** priced by scope and SLAs.

---

## Products

### Current (SMB)

Self‑service Lightning wallet + API for companies. Instant, cash‑final payments; team access; curated LNbits integrations.

*Near‑term additions*: tenant console, one‑click upgrades & version pinning, metrics/alerts, backup & recovery.

### Conductor (Enterprise)

Lightning gateway for fintechs/custodians/banks. Signer separation and compliance hooks for regulated contexts.

*Near‑term additions*: enclave/HSM integration, HA orchestration, audit logging, policy engine.

---

## Architecture

### Today (MVP)

* **Hosting:** Per‑tenant VPS on **Contabo** (Ubuntu).
* **Wallet engine:** **LNbits** (+ curated extensions).
* **Node & channels:** **CLN** via **Breez SDK** with **Greenlight** for channel/node hosting/state.
* **Signer:** **VLS** colocated with the app (no enclave/HSM yet).
* **Network/Security:** Per‑instance firewall; minimal SSH; individual keys.
* **Ops:** Ansible + manual steps; version pinning for LNbits.

### Direction (team to validate/reshape)

* **Orchestration:** **Nomad** preferred (Kubernetes still open).
* **Isolation:** **Kata** or **Firecracker** for app/signer boundaries.
* **Deploys:** Image‑based releases, rollbacks, instance pinning.
* **Edge:** Reverse proxy, automated TLS, DNS routing to customer subdomains.
* **Security:** Envelope encryption; **SSS‑backed recovery**; IDS/immutable audit trails for Conductor.
* **Observability:** Prometheus, Grafana, central logs, alerts with runbooks.
* **APIs & UIs:** Provisioning & Billing APIs; **Tenant Console**; **Admin Console**.


---

## Security & Compliance

**Principles**

* Self‑custody by design — provider cannot move funds.
* Least privilege and minimal human access on tenant hosts.
* Clear separation of duties between signer, node, and application (target state).

**MVP controls**

* Per‑tenant VPS, individual SSH keys, basic firewall, pinned LNbits versions.

**Planned (not started)**

* Compute isolation (Kata/Firecracker), envelope encryption, SSS recovery.
* Intrusion detection, centralized logs/alerts, auditable ops.

**Compliance**

* **Current:** self‑custody product; no KYC needed for wallet use.
* **Conductor:** KYC/AML modules, audit logging & retention, optional enclave/HSM, SIEM export.

---

## Operations

**Today**

* Ansible + manual steps, manual DNS/TLS, manual credentials hand‑off.
* No fleet‑wide monitoring.

**Planned**

* Provisioning API (create tenant → DNS+certs → one‑time credentials), image‑based upgrades.
* Grafana/Prometheus, log aggregation, alerts with runbooks.
* Customer‑triggered upgrades; provider warnings for end‑of‑support versions.

---

## APIs & Integrations

* **Current:** LNbits HTTP endpoints for invoices/payments; no public Tidebinder API yet.
* **Planned:** Provisioning API; Payments Automation API (create/pay invoice, status, webhooks); Console APIs; curated LNbits extensions (e‑commerce, POS, payouts). Public account creation on hosted LNbits to be disabled.

---

## Roadmap (themes)

* Stabilize the MVP fleet (hardening, no root SSH, version pinning, fix Breez seed overwrite on redeploy).
* Minimal control plane: Provisioning/Billing APIs, automated DNS/TLS, one‑time credentials.
* Observability first: metrics, dashboards, logs, alerts, runbooks.
* Read‑only Tenant Console → add safe actions (upgrade/restart) with audit.
* Backup & Recovery: encrypted backups with SSS‑based restore UX.
* Signer isolation & stronger runtime isolation (Kata/Firecracker).
* Compliance pack for Conductor (audit trails, retention, optional enclave/HSM).

---

## Market & Competition (selected)

**Self‑custody / infra:** Lightspark · Voltage · Shuken · LNbits.com (hosting) · Bitnoder · Galoy · nodana.io · eggstr · cometplatform
**Custodial processors/wallets:** OpenNode · River · ZEBEDEE · Blink
**Positioning:** Tidebinder focuses on **self‑custody + automation** for businesses; Conductor adds **enterprise controls & compliance hooks**.

---

## Partnerships & Ecosystem (pipeline / to validate)

* **Breez** (SDK, liquidity), **Blockstream** (Greenlight), **LNbits** (core app).
* **Telekom** (EU DCs, potential LSP hosting for FIs).
* Optional hosted interfaces: **BTCPay Server**, **Cashu mints**, **LNURL**, **BOLT Card**, **Torq**, **bolt.observer**, **RTL**.

---

## Org & Tooling (current state / intentions)

* **Domains:** `tidebinder.com`, `tidebinder.dev`, `tidebinder.app`.
* **Website:** pre‑launch wordpress web site; hosting via Raidboxes.
* **Branding:** logo & branding guide by David.
* **Email:** temporarily via DW Innovat Google Org → move to dedicated Workspace post‑launch.
* **Internal chat:** Signal.
* **Potential vendors:** getlago.com (billing), Prometheus/Grafana/Sentry (monitoring), aikido.dev (security). All are candidates to be validated.

---

## Pricing

* **Current:** €21/mo minimum. **Alpha:** €9/mo (grandfathered).
* **Conductor:** solution pricing (scope, SLA, compliance options).

---

## Technical Founder Team

Looking for a small senior team of 3-4 egineers with complementary skills:

* **Platform/DevOps:** Nomad/K8s, networking, images, TLS/DNS, Terraform/Ansible, CI/CD.
* **Backend (Payments/Integrations):** LNbits plugins, payment flows, webhooks, accounting boundary.
* **Security:** threat model, hardening, envelope encryption, SSS recovery, IDS/log policy.
* **Frontend (Console):** React (Tailwind + shadcn), auth, metrics UX, webhooks tooling.
* **Lightning Protocol:** CLN + Breez SDK, signer separation, liquidity & channel policy.

---

## License & Open Source

To be decided with new co‑founders. Options considered: **SSPL/AGPL** for APIs with a proprietary control plane.

---

## Contact

**Daniel Wingen** — reach out with your brief plan and which parts you’d like to own.
