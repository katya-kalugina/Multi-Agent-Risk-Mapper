# Multi-Agent Risk Mapper

**An open-source tool for mapping risks in multi-agent AI systems deployed in healthcare.**

Part of the [AI Governance Toolkit](https://github.com/katya-kalugina/AI-Governance-Toolkit) by [@katya-kalugina](https://github.com/katya-kalugina).

---

## The problem

Current regulatory frameworks — the EU AI Act, MDR, and even the EHDS — were designed to evaluate static, single-model AI systems. They are structurally ill-equipped to handle multi-agent architectures, where autonomous agents interact, delegate tasks, and pass outputs between each other without human intervention at each step.

When a diagnostic agent produces a hallucination and an execution agent acts on it, the error propagates across the system before any oversight mechanism can intervene. This is not a theoretical scenario — it is the foreseeable operational reality of agentic AI in clinical decision support, patient interaction, and care coordination.

The result is what this tool terms the **Multi-Agent Accountability Gap**: a structural absence of legal clarity regarding who bears responsibility when no single agent, developer, or deployer is fully in control of the system's behaviour.

---

## What this tool does

The **Multi-Agent Risk Mapper** is an interactive Streamlit application that helps AI developers, healthcare providers, legal professionals, and ethics board members assess the risk profile of a multi-agent pipeline before deployment.

Given a described agent pipeline, the tool:

1. **Classifies each agent** along four capability dimensions (Kasirzadeh & Gabriel, 2023)
2. **Maps five behavioural risk categories** across the full pipeline, with cascade amplification modelling
3. **Translats risk scores into quality controls**: human-in-the-loop escalation points, dynamic autonomy thresholds, etc.


The tool is designed to operationalise risk assessment as a continuous, architecture-sensitive process — not a point-in-time checklist.

---

## Risk taxonomy

The five behavioural risk categories modelled in this tool draw on three sources:

### 1. GPAI Code of Practice 
The Code identifies critical agentic behavioural risks including **goal-directed behaviour**, **power-seeking**, **agent collusion**, and **coordination failures** (Appendix 1.3.2), as well as a dedicated systemic risk category — **loss of control** — defined as the human inability to direct, modify, or shut down a model due to self-replication, self-improvement, deception, or resistance to goal modification (Appendix 1.4).

> European Commission. *GPAI Code of Practice*. July 2025. [artificialintelligenceact.eu](https://artificialintelligenceact.eu/code-of-practice-overview/)

### 2. UC Berkeley Agentic AI Risk-Management Standards Profile 
This profile — which extends the NIST AI RMF with agentic-specific guidance — provides a structured taxonomy of risks unique to agent architectures, including **goal misalignment**, **unauthorized autonomous actions**, **cascading system failures**, and **malicious exploitation**. It also introduces a six-level autonomy scale (L0–L5) and frames powerful agents as "untrusted entities" by default.

> CLTC, UC Berkeley. *Agentic AI Risk-Management Standards Profile*. February 2026. [cltc.berkeley.edu](https://cltc.berkeley.edu/wp-content/uploads/2026/02/Agentic-AI-Risk-Management-Standards-Profile.pdf)

### 3. Kim et al. — First systematic survey of agentic AI attack and defense landscape
The first systematic mapping of attack classes specific to multi-agent systems, documenting: **cross-tool propagation** (compromise cascading through an agent's action chain), **authority escalation through permitted scopes**, and **indirect prompt injection via external content**.

> Kim et al. Survey cited in: *AI Agents Under EU Law: A Compliance Architecture for AI Providers*. arXiv:2604.04604, April 2026.

---

## Agent classification framework

Each agent in the pipeline is scored along four dimensions from Kasirzadeh & Gabriel (2023):

| Dimension | Scale | Description |
|-----------|-------|-------------|
| **Autonomy (A)** | A1–A5 | From instruction-following to fully autonomous operation without human oversight |
| **Efficacy (E)** | E1–E5 | From simulated environments to direct physical/clinical action |
| **Goal Complexity (GC)** | GC1–GC5 | From a single fixed task to autonomous generation of goal structures |
| **Generality (G)** | G1–G5 | From narrow single-domain to universal cognitive capability |

> Kasirzadeh, A. & Gabriel, I. (2023). In conversation with artificial intelligence: aligning language models with human values. *Philosophy & Technology*, 36(2). [doi:10.1007/s13347-023-00606-x](https://doi.org/10.1007/s13347-023-00606-x)

Pipeline-level risk scores are computed as weighted aggregates across all agents, with amplification modifiers for pipeline length and architecture type (sequential / supervisor / swarm).

---

## Healthcare context

In healthcare, the stakes of misconfigured multi-agent pipelines are uniquely high:

- Agents operate on sensitive health data governed by GDPR, MDR, and the emerging EHDS
- Errors can be **irreversible** — a plausible but incorrect diagnostic output is arguably more dangerous than an obviously wrong one, because it is less likely to trigger human scepticism
- Existing conformity assessment procedures under MDR were designed for static Software as a Medical Device (SaMD) — not for adaptive, post-deployment-learning agentic systems

This tool is intended to support — not replace — formal risk assessment and regulatory compliance processes.

---

## Research context

This tool is developed as part of research into the **Legal and Ethical Governance of Multi-Agent Generative AI in Healthcare**, building toward an Agile AI Governance Framework for Healthcare (AAGF-H).

The central argument: risk assessment and quality obligations must **co-evolve** with AI capabilities — replacing static compliance checklists with dynamic, architecture-sensitive governance mechanisms.

---

## Roadmap

- [x] Agent capability profiling (Kasirzadeh & Gabriel dimensions)
- [x] Pipeline-level behavioural risk mapping (5 categories)
- [ ] Regulatory gap analysis (EU AI Act / MDR / EHDS / PLD 2024)
- [ ] Autonomy threshold calculator (METR-based)
- [ ] Accountability chain visualiser
- [ ] Export to structured risk report (PDF)

---

![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)

<small>
Copyright (c) 2024-2026 Ekaterina Kalugina.

The content of this repository are licensed under the [CC BY-NC-SA 4.0](./LICENSE) license. 
<small>

