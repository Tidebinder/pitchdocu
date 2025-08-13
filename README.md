# Tidebinder

**Lightning payments infrastructure for businesses — self‑custody, instant settlement, automation**

> This document is written for developers who might join as co‑founders or early engineers. It explains **why** Tidebinder exists, what **runs today**, what’s **missing**, and the **direction** — leaving room for the new team to reshape the plan. Only the “Current state (MVP)” section should be treated as factual today.


## Vision — why this exists

Every business should be able to get paid and pay others instantly, without needing a bank, a payment terminal, or approval from anyone. That kind of freedom shouldn’t be a luxury. It should be the default.

We see a world where digital payments feel like cash: **Instant. Final. In your hands.** No gatekeepers. No delays. No compromises.

We’re working to make this freedom real and practical for businesses: remove complexity, build trust, and simplify the infrastructure so anyone can plug into the Lightning Network and operate with full financial control and sovereignty.

**Bitcoin** provides the foundation. **Lightning** provides speed. **Tidebinder** turns it into something any business can use easily.


## Products Overview

### Current (ICP: SMB)

A business‑ready Lightning wallet with **UI + API + accounting** provided by **LNbits** (together acting as a “wallet engine”). Instant, cash‑final payments, team access, and extensions for common use‑cases.

### Conductor (ICP: Enterprise/Financial Industry)

A Lightning **gateway** for fintechs/custodians/banks to add self‑custody Lightning rails behind user accounts. Target capabilities: signer separation (enclave/HSM options), audit trails, policy engine, HA orchestration, and compliance hooks.

## Pricing and GTM ##

**Pricing (today):** Current standard **€21/mo** (alpha users grandfathered at **€9/mo**). Conductor is solution‑priced by scope/SLA.

**Go‑to‑market approach:** Start with SMBs to build references and trust, then expand to enterprise (financial industry). Iterate quickly alongside customers.


## Current state (MVP)

What runs in production for paying alpha users today (Contabo‑based MVP):

* **Hosting:** Per‑tenant VPS on **Contabo** (Ubuntu).
* **Wallet engine:** **LNbits** providing **UI/API + accounting**.
* **Node & channels:** **Breez SDK** with **Greenlight** (which is **CLN** as a managed service) for channel/node state.
* **Signer:** **Validating Lightning Signer (VLS)** colocated in the same environment.
* **Provisioning:** Not fully manual — there is a **Rust control plane** plus scripts that provision VPSes and bootstrap LNbits via **Ansible**. These are **not stable yet** and **not publicly deployed**; manual steps are still used to ensure reliability.
* **Access:** Minimal SSH usage, but **root access remains available** to support alpha users efficiently.
* **Updates:** Version pinning for LNbits; upgrades are performed case‑by‑case.
* **Compliance (today):** **Tax‑compliant exports** for accounting.

> **Important:** There is **no** cloud control plane, **no** fleet‑wide observability/alerting, and **no** backup/restore flow yet. SSS‑based recovery has **not started**.

## What’s missing (high level)

The following are **not** in place and are candidates for the new core team to design and build:

1. **Control plane — stabilize MVP deployment**

   * Harden and deploy the existing **Rust control plane** for tenant lifecycle (create/update/destroy), DNS/certs, credentials issuance, version pinning.
   * Make it **idempotent**, testable, and observable.

2. **Tenant Console (account‑level)**

   * A customer‑facing UI that surfaces **status, version, usage, billing state, and alerts**.
   * As much logic as possible should live in/behind the Console **now**, so it can later drive a **cloud control plane** with minimal rework.

3. **Cloud control plane (future)**

   * Multi‑tenant orchestration, policy, and fleet automation. The **Console backend** should already be designed to switch its target from the MVP VPS control plane to this cloud control plane.

4. **Reliability & safety**

   * **Backups & recovery** with envelope encryption and **Shamir Secret Sharing (SSS)** — design + UX for non‑technical users.
   * **Observability & alerting:** Prometheus/Grafana, log aggregation, alert rules, and runbooks.
   * **Isolation & security:** Kata/Firecracker for workload boundaries; signer isolation beyond colocation.

5. **Billing & metering**

   * Usage metering and invoices; integrate with a billing provider (e.g., Lago) — exposed via the Console.

6. **Enterprise path (Conductor)**

   * Signer separation with enclave/HSM options, compliance logging, retention policies, and policy engine (based on demand/LOIs with SMB brokers/fintechs/custodians).


## Architecture overview

### Components (MVP)

* **LNbits (wallet engine):** Provides the **UI and REST API** plus **accounting** for wallets and payments; curated extensions cover e‑commerce/POS/payouts.
* **CLN via Breez SDK + Greenlight:** Channel and node state are managed by Greenlight (a managed **CLN** service), integrated through Breez SDK.
* **VLS (signer):** Authorizes Lightning operations; currently **colocated** with the app for MVP simplicity.
* **Reverse proxy:** TLS termination and routing (basic today).
* **Provisioning:** Rust control plane + Ansible bootstrap per tenant; Terraform for Contabo where applicable.
* **Secrets & access:** Individual SSH keys; **root access available** for support in MVP; target is short‑lived access and audited actions.

### Direction (subject to team decision)

* **Orchestration:** **Nomad** preferred (Kubernetes still on the table after discovery).
* **Isolation:** **Kata** or **Firecracker** for strong runtime boundaries (especially for signer and LNbits).
* **Deployments:** Image‑based releases with rollbacks and **instance pinning**.
* **Edge:** Automated DNS + certificates; per‑tenant subdomains; stricter firewalling.
* **Security roadmap:** Envelope encryption for secrets; SSS‑backed recovery; intrusion detection; immutable audit trails (for Conductor).
* **Observability:** Prometheus + Grafana dashboards per tenant and fleet; centralized logs; actionable alerts with runbooks.
* **APIs & UIs:** Provisioning API; Payments Automation API; Tenant Console and Admin Console — designed to control the MVP now and the cloud plane later.


## Operations today (and desired end‑state)

* **Provisioning (today):** Create Contabo VPS → run Ansible to install/configure LNbits & integrations → connect Breez/Greenlight funding → manual DNS/TLS → hand over credentials.
* **Provisioning (target):** One call to Provisioning API → VPS or cloud resource created → DNS + TLS automated → **one‑time credentials** returned → status streaming to Console.
* **Access policy:** Keep root for alpha support **for now**; move towards no interactive root, short‑lived access, and full auditing as automation matures.
* **Upgrades:** Today manual/pinned; target **customer‑triggered** upgrades with staged rollouts and rollbacks.
* **Disaster recovery:** Not implemented; target encrypted backups with tested restore drills and SSS‑mediated key recovery.


## APIs & integrations

### What exists now

* **LNbits REST API** for invoices, payments, balances, and extensions.

### What we plan (directional)

* **Provisioning API** (idempotent): create tenant → allocate host → DNS + certs → seed/credentials (returned exactly once) → health stream.
* **Payments Automation API:** create invoices, pay invoices, query status; **webhooks** for state changes; clear accounting boundaries versus LNbits.
* **Console APIs:** tenant status, metrics, logs, alerts, billing state; actions with audit (upgrade/restart/rotate keys when applicable).

> Public account creation on LNbits are disabled; tenants operate within their own instances.


## Security & compliance

**Principles**

* **Self‑custody by design** — provider cannot move funds.
* **Least privilege** and minimal human access on tenant hosts.
* **Separation of duties** between signer, node, plug-ins and application (as we evolve beyond MVP).

**MVP controls**

* Per‑tenant VPS, individual SSH keys, basic firewall, LNbits version pinning.

**Planned**

* Runtime isolation (Kata/Firecracker), envelope encryption, **SSS‑based recovery**.
* Intrusion detection, centralized logs/alerts, auditable ops/actions.

**Compliance**

* **Current:** **Tax‑compliant exports** for accounting.
* **Enterprise/Conductor:** KYC/AML modules, audit logging & retention, SIEM export, optional enclave/HSM.


## Roadmap themes (no deadlines)

* **Stabilize MVP fleet:** hardening, fix LNbits, update Breez, remove drift, write runbooks.
* **Control plane v0:** make the Rust control plane stable, idempotent, with tests and metrics; automate DNS/TLS and credentials.
* **Tenant Console v0:** read‑only status/version/usage; then safe actions (upgrade/restart) with audit; expose billing state.
* **Observability & alerting:** Prometheus/Grafana, logs, sensible alerts tied to Lightning flows (invoice failures, liquidity events, latency).
* **Backups & recovery:** encrypted backup streaming, **SSS** recovery UX suitable for non‑technical operators; regular restore drills.
* **Isolation & security:** signer isolation beyond colocation; Kata/Firecracker where it makes sense; envelope encryption rollout.
* **Enterprise track (Conductor):** enclave/HSM path, compliance pack, HA orchestration, policy engine — guided by LOIs and paying demand.
* **Migration path:** design Console/backend such that it can switch from the MVP VPS control plane to a future cloud control plane with minimal friction.


## Market & competition (selected)

* **Self‑custody / infra:** Lightspark · Voltage · Shuken · LNbits.com (hosting) · Bitnoder · Galoy · nodana.io · eggstr · cometplatform
* **Custodial processors/wallets:** OpenNode · River · ZEBEDEE · Blink

**Positioning:** Tidebinder focuses on **self‑custody + automation** for businesses; Conductor adds **enterprise controls & compliance hooks**. We start with SMBs to earn references, then step into enterprise with evidence.


## Partnerships & ecosystem (pipeline / to validate)

* **Breez** (SDK, liquidity), **Blockstream** (Greenlight), **LNbits** (core app).
* **Telekom** (EU data centers; potential LSP hosting for financial institutions).
* Optional hosted interfaces/services: **BTCPay Server**, **Cashu mints**, **LNURL**, **BOLT Card**, **Torq**, **bolt.observer**, **RTL**.


## Org & tooling (current state / intentions)

* **Domains:** `tidebinder.com`, `tidebinder.dev`, `tidebinder.app`.
* **Website:** pre‑launch site exists; prior hosting via Raidboxes (reconfirm/migrate as needed).
* **Branding:** to be changed - including the name.
* **Email:** temporarily shared Google workplace Org&#x20;
* **Internal chat:** Signal (team can propose alternatives).


## Team needs (complementary skills)

* **Platform/DevOps:** Nomad/K8s, networking, images, TLS/DNS, Terraform/Ansible, CI/CD, release engineering.
* **Backend (payments/integrations):** LNbits plugins, payments automation, webhooks, accounting boundaries, testing.
* **Security:** threat model, host baseline, envelope encryption, **SSS** recovery, IDS/log policy.
* **Frontend (Console):** React (Tailwind + shadcn), auth/session, metrics UX, webhook tooling.
* **Lightning protocol:** CLN + Breez SDK, signer separation, liquidity/channel policy.

> These are **example profiles**, not a mandate. The new team will reshape roles and scope.


## Pricing

* **Current:** starting at €25/mo with average deal sized at €200/m. **Alpha:** €9/mo (grandfathered).
* **Conductor:** solution pricing (scope, SLA, compliance options) starting at €2k/m


## License & open source

To be decided with the new co‑founders. Options on the table: **SSPL/AGPL** for public APIs with a proprietary control plane.


## Contact

Reach out with your approach and which parts you’d like to own. We’ll co‑create the plan and timelines together: daniel@tidebinder.com
