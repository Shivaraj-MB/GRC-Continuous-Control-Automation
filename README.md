# GRC-Continuous-Control-Automation

**Author:** Shivaraj M. B. | Third-Party Risk Management (TPRM), IT GRC & Compliance Automation  
**Project Type:** Completed MCA Cyber Security Capstone PoC *(Grade: A+, JAIN University, 2026)* — evolved conceptually from a 2nd-place internal Hackathon AI VRA prototype.

> **Synthetic Data & Scope Notice:** This repository publishes the **system architecture blueprint, normalized data schema ([`data_schema.md`](./data_schema.md)), Human-in-the-Loop governance model ([`hitl_governance.md`](./hitl_governance.md)), and executive Power BI dashboard outputs** for a personal academic proof-of-concept built on **100% synthetic data** (30 synthetic multi-framework audit PDFs across 20 fictional vendors spanning 2025–2026). No current or former employer data, code, or intellectual property is used or referenced. Technical architecture and implementation walkthroughs are available on request during interviews.
> 
IP Notice: This repository contains the architectural blueprint, data methodology, and dashboard visualizations for a proprietary Third-Party Risk Management (TPRM) automation pipeline. To protect intellectual property, the core Python ETL scripts, GCP Document AI configurations, and proprietary algorithmic risk-scoring engines are withheld.

---

## 1. The Enterprise Problem
Conventional Third-Party Risk Management (TPRM) programs rely heavily on manual, point-in-time vendor risk assessments. Critical assurance evidence—such as SOC 2 Type II reports, ISO/IEC 27001 certificates, audit findings, and security questionnaires—remains trapped inside unstructured PDFs. Manual extraction creates recurring operational bottlenecks, delays vendor onboarding, and limits continuous visibility into control drift between annual review cycles.

---

## 2. The Architectural Solution (4-Tier Hybrid CCM Pipeline)
To demonstrate how traditional TPRM can transition toward Continuous Control Monitoring (CCM), I designed a 4-tier automation pipeline validated against a synthetic 20-vendor multi-year dataset (2025–2026):

* **Tier 1 — Intelligent Document Processing (IDP):** Uses **Google Cloud Document AI (Form Parser)** to parse layout tables and extract key-value control evidence from unstructured synthetic audit PDFs (ISO/IEC 27001, SOC 2, NIST CSF, CIS, MITRE).
* **Tier 2 — Python / Pandas Risk Engine:** Cleanses OCR artifacts, normalizes schema attributes ([`data_schema.md`](./data_schema.md)), and computes baseline Inherent and Residual Risk scores across InfoSec, BCP/DR, Compliance, and SLA domains.
* **Tier 3 — Human-in-the-Loop (HITL) Governance ([`hitl_governance.md`](./hitl_governance.md)):** Enforces a mandatory human-oversight checkpoint before records commit to the master dataset—enabling Lead Auditors to document compensating controls, log rationale, and override automated risk scores while preserving an immutable audit trail.
* **Tier 4 — Idempotent Persistence & Executive Visualization:** Applies idempotent upsert logic to prevent duplicate records across recurring assessment cycles and feeds a **Power BI** executive decision-support dashboard.
  
   <img width="1379" height="796" alt="image" src="https://github.com/user-attachments/assets/04215636-0648-4abf-876b-3d92e16eb811" />

---

## 3. Governance Outcomes & Regulatory Alignment
* **Reduced Manual Bottlenecks:** Automates repetitive PDF parsing and data normalization (conceptually targeting 75–80% manual analysis-time reduction), allowing risk assessors to focus on control gaps, root-cause remediation, and vendor negotiations.
* **Audit & Regulatory Defensibility:** Embedding a structured HITL exception registry aligns automated risk scoring with human-oversight, accountability, and evidentiary expectations across **ISO/IEC 27001**, **APRA CPS 230/234**, **EU DORA**, **GDPR**, and the **EU AI Act**.
* **Executive Risk Visibility:** Consolidates multi-framework findings into year-over-year risk matrices and residual-risk trendlines across InfoSec, BCP/DR, and Compliance domains.
   
     <img width="1291" height="716" alt="image" src="https://github.com/user-attachments/assets/a9185f27-062e-484c-835c-e289b9cab26c" />
                                           Figure 4.2: TPRM Executive Dashboard

---

## 4. Repository Contents
* [`README.md`](./README.md) — Executive overview, 4-tier architecture, regulatory mapping, and dashboard outputs.
* [`data_schema.md`](./data_schema.md) — Abstract input/output data model used to normalize extracted control evidence for idempotent upserts.
* [`hitl_governance.md`](./hitl_governance.md) — Human-in-the-Loop (HITL) exception registry workflow and auditor override trail specification.
* [`LICENSE`](./LICENSE) — LICENSE — All Rights Reserved (Proprietary Notice).

---

## 5. Connect
* **GitHub Profile:** [Shivaraj-MB](https://github.com/Shivaraj-MB)
* **LinkedIn:** [Shivaraj M B](https://www.linkedin.com/in/shivaraj-basavanagoudar/)
* **Location:** Bengaluru, India *(Available immediately for Full-Time & C2H roles across IT GRC, TPRM, GRC Automation, and Vendor Governance)*
  ...

