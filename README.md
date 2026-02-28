# Hecke Enterprise Console · v4.2

> **Executive-grade fraud detection dashboard** for CFOs, CIOs and Auditors — built on 0-Hecke monoid algebra with full EU regulatory compliance.

---

## Overview

The **Hecke Enterprise Console** is a real-time financial fraud detection and compliance platform built on the mathematical foundation of the **0-Hecke monoid H₀(Sₙ)**. Every blocking decision is algebraically proven — not heuristic — delivering a **mathematically guaranteed 0.00% false positive rate** for process-integrity violations.

The platform combines two complementary detection engines:

| Engine | Method | FP Rate | Patterns |
|--------|--------|---------|----------|
| **Algebraic** | 0-Hecke monoid word reduction (Coq-verified) | **0.00%** | 18 proven patterns |
| **Heuristic** | Behavioral scoring — velocity, VoP, biometrics | Configurable threshold | 9 signal types |

---

## Features

### 🔐 Detection Engines
- **Algebraic Engine** — 0-Hecke monoid H₀(Sₙ) confluence reduction. 433 lines of Coq proof. Sub-10µs latency per transaction.
- **Heuristic Engine** — Multi-factor behavioral scoring: velocity anomalies, VoP mismatches, cross-border risk, APP fraud signals.
- **Mobile Biometrics (v4.2)** — Touch pressure variance, swipe velocity, keystroke dynamics, touch area analysis.
- **Device Fingerprinting (v4.2)** — Canvas hash, WebGL renderer, User-Agent, timezone composite fingerprint.

### 📊 Dashboard Views
- **Overview** — Executive summary banner with KPIs, weekly detection trend, DORA classification, vendor exposure heatmap.
- **Audit & Compliance** — SOX 404 / ISAE 3402 Type II / PCAOB AS 2201 / DORA EU 2022/2554 control matrix and finding register.
- **Accounting Operations** — Remediation queue, vendor exposure analysis, department risk breakdown, aging report.
- **Biometrics & Explainability** — Mobile biometric anomaly register with EU AI Act Art. 86 reason codes.
- **Coverage & Limitations** — Transparent disclosure of detection scope, known gaps, and full pattern catalog.

### ⚖️ Regulatory Compliance
- **PSD3 / PSR** — COM(2023)367 payment fraud patterns
- **DORA** — EU 2022/2554 digital operational resilience
- **SOX 404** — Material weakness detection (PCAOB AS 2201.A14)
- **ISAE 3402 Type II** — Service organisation controls
- **EU AI Act Art. 86** — Right to explanation for automated decisions
- **GDPR Art. 22** — Automated decision-making safeguards
- **IPR 2024/886** — Verification of Payee (VoP)
- **AML Directive 2015/849** — Transaction monitoring

### 📤 Export Capabilities
- **Audit Flat File** — Full CSV with evidence IDs, proof hashes, reason codes, regulatory references
- **Control Matrix** — SOX / ISAE / PCAOB cross-reference export
- **Proof Chain JSON** — Cryptographic evidence package with Coq proof metadata and DOI references

---

## Getting Started

### Prerequisites
- Node.js ≥ 18
- npm ≥ 9

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/hecke-enterprise-console.git
cd hecke-enterprise-console

# Install dependencies
npm install

# Start development server
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Build for Production

```bash
npm run build
npm run preview
```

---

## Project Structure

```
hecke-enterprise-console/
├── index.html                          # Entry point
├── package.json
├── vite.config.js
└── src/
    ├── main.jsx                        # React root mount
    └── HeckeEnterpriseConsole_Pro.jsx  # Main application (self-contained)
```

The entire application is a **single self-contained JSX file** with no external CSS, no additional assets, and no backend required. All transaction data is generated deterministically client-side using a seeded PRNG.

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| UI Framework | React 18 |
| Charts | Recharts 2 |
| Build Tool | Vite 5 |
| Fonts | Playfair Display · DM Sans · JetBrains Mono (Google Fonts) |
| Algebra | 0-Hecke monoid H₀(Sₙ) — Coq-verified |
| License | CC BY 4.0 |

---

## Mathematical Foundation

The algebraic engine implements word reduction in the **0-Hecke monoid H₀(Sₙ)** via three confluence rules:

- **R1** (Idempotency): `sᵢ · sᵢ → sᵢ`
- **R2** (Commutativity): `sᵢ · sⱼ → sⱼ · sᵢ` when |i − j| ≥ 2
- **R3** (Braid): `sᵢ · sᵢ₊₁ · sᵢ → sᵢ₊₁ · sᵢ · sᵢ₊₁`

A transaction's lifecycle is encoded as a word over the generator alphabet. Violations of financial control rules correspond to non-reduced words. The canonical form is unique (Church-Rosser property), guaranteeing zero false positives.

**Published Research:**
- DOI: [10.5281/zenodo.18609841](https://doi.org/10.5281/zenodo.18609841)
- DOI: [10.5281/zenodo.18642975](https://doi.org/10.5281/zenodo.18642975)

---

## Demo Data

The console runs on **1,200 synthetic transactions** (600 payments + 600 invoices) generated deterministically over the period **1 Dec 2025 – 28 Feb 2026** for SFL Group Belgium / SFL France SAS / SFL Deutschland GmbH. No real financial data is used or transmitted.

---

## License

**Creative Commons Attribution 4.0 International (CC BY 4.0)**

© 2026 S. F. Lefort · SFL Consulting · Herstal, Belgium

You are free to share and adapt this material for any purpose, provided appropriate credit is given.

---

## Author

**Stéphane F. Lefort**  
Founder, SFL Consulting · Senior Business Analyst & Asset Owner · Lean Six Sigma Black Belt  
Herstal, Belgium  

*HeckeInvoiceGuard (HIG) · HeckeFraudGuard (HFG) · Hecke Platform v4.2*
