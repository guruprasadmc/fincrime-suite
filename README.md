# FinCrime Suite

**A self-built, end-to-end AML/CFT compliance pipeline** — an open-source based, multi-agent system that takes a transaction from ingestion through detection, human-reviewed case escalation, and a filed Suspicious Activity Report, with every step logged for audit.

> 📄 This is a **documentation showcase repository** — project write-ups, screenshots, and diagrams only. No source code is included here.

![High-level architecture](images/high-level-architecture.png)

---

## Project Brief

FinCrime Suite was built to answer one question: **what does an AML/CFT compliance function actually look like end to end, as a working system** — rather than as separate topics in a training course?

A real compliance team experiences transaction monitoring and case management as one continuous pipeline, not isolated subjects. This project builds that whole pipeline: a transaction is ingested, scored against rules and models, triaged into an alert, escalated into a case by a human reviewer, and — in the more serious cases — turned into a filed Suspicious Activity Report, with every step logged for audit.

It runs against a real (synthetic but realistic) transaction dataset, to surface the genuine engineering problems: alert volume, false positives, human review bottlenecks, and the constant tension between automation and auditability.

## Outcomes

- The full pipeline runs end to end against the real **6.36-million-transaction** dataset.
- The fraud model reaches **96.2% precision and 99.8% recall** against labeled fraud, compared with under 1% recall for the dataset's own naive baseline flag.
- Monitoring rules and the Travel Rule check run as genuine **streaming consumers**, not one-off batch scripts.
- Roughly **27% of the 1.6 million alerts** generated actually reach a human reviewer after triage, with the rest auto-closed on calibrated severity thresholds.
- The whole system starts with a single script; transactions stream in at a controlled rate; alerts, cases, and SAR drafts appear live on a dashboard, with every step recorded in an audit log.

Beyond the numbers: this project demonstrates the ability to take AML/CFT domain knowledge and turn it into a working, auditable system end to end — not just describe how transaction monitoring is supposed to work, but build something that actually does it.

## Live Dashboard

| | |
|---|---|
| ![Dashboard summary](images/dashboard-summary.png) | ![SAR report view](images/dashboard-sar-report.png) |
| **KPI overview** — alert volume, severity mix, case → SAR funnel | **SAR drafts view** — narratives awaiting compliance sign-off |

![Transaction data view](images/dashboard-transaction-data.png)
*Live transaction stream with enrichment and detection flags.*

## Agents and Orchestration

A multi-agent pipeline, not a monolith — **eight agents, each with one job**:

- **Ingestion agent** replays transactions as a live stream.
- **CDD agent** enriches each transaction with the customer's risk profile, and escalates that profile automatically after too many high-severity alerts.
- **Transaction Monitoring agent** runs six rule-based typologies — structuring, rapid movement of funds, large cash transactions, high-risk-customer activity, velocity spikes, and round-tripping.
- **Fraud Scoring agent** runs a trained model in parallel; a **Travel Rule agent** checks qualifying transfers for complete originator/beneficiary information.
- **Alert Triage agent** decides what auto-closes versus what escalates.
- **Case Management agent** — orchestrated through LangGraph — opens a case and pauses for a human reviewer's decision before anything proceeds, then pauses again before a drafted SAR can move to "filed."

That human-checkpointed workflow is what LangGraph is actually for here: a durable, auditable state machine that knows how to stop and wait for a person.

## Design Philosophy

- Built in **phases** rather than all at once — started with a batch pipeline running the full dataset through the detection logic with no streaming infrastructure, purely to prove the domain logic first. Only after that worked: real-time streaming, then deeper CDD and Travel Rule logic, then the case-management workflow, then observability, and only last — as an explicitly optional layer — an AI-assisted narrative writer.
- **Every alert, triage decision, and case escalation is produced by deterministic rules or a classical machine-learning model — never by a language model.**
- An AI model only ever touches the *wording* of a SAR draft after a human has already decided the case is going somewhere — it never decides what counts as suspicious.

## Data Source

- The [**"Synthetic Financial Datasets For Fraud Detection"**](https://www.kaggle.com/datasets/ealaxi/paysim1) dataset from Kaggle (also known as PaySim) — 6.36 million synthetic mobile-money transactions modeled on real patterns from an African mobile money provider, including 8,213 labeled fraud cases.
- A synthetic population of roughly 27,000 customers and accounts with realistic AML risk attributes — risk rating, PEP status, sanctions flag, country — none of it real personal data.
- The database schema covers customers, accounts, transactions, alerts, cases, Travel Rule records, SAR drafts, and an **immutable audit log** recording every state change any agent makes.

## Tools and Technologies

Built entirely on **open-source tools — no paid API anywhere in the core pipeline**:

| Layer | Choice |
|---|---|
| Language | Python |
| ML / data | scikit-learn (fraud model), pandas |
| System of record | PostgreSQL (SQLAlchemy + Alembic) |
| Streaming | Redpanda — a lightweight Kafka-compatible broker |
| Orchestration | LangGraph — a state machine built for long-running, human-in-the-loop workflows |
| Observability | Streamlit + Altair |
| Optional SAR narrative | A small open-weight model running locally via Ollama — never hosted, never part of the decision logic |

## Background

- Completed structured AML/CFT training (via Sumsub) covering AML fundamentals, transaction monitoring, fraud prevention, and the Travel Rule.
- Wanted to go further than the training and see how those concepts actually become software, not just policy — this project is that step.
- Working Python knowledge; used AI-assisted development (Claude Code) as a pair-programmer throughout — directing the architecture, reviewing every design decision, and making the final calls, while the AI accelerated implementation.
- The combination this project set out to demonstrate: **real compliance domain knowledge plus the ability to direct a genuine technical build.**

## Full Write-Ups

The two documents below cover the project in full detail — objective, scope, phase-by-phase build history, architecture diagrams, database schema, and technology decisions.

- 📘 [**Detailed Project Document**](documents/FinCrime%20Suite%20-%20Detailed%20Project%20Document.pdf) — objective, scope, phased roadmap, and outcomes
- 📗 [**Detailed Design Document**](documents/FinCrime%20Suite%20-%20Detailed%20Design%20Document.pdf) — architecture diagrams, technology stack, and technical implementation

---

*Prepared by Chandrasekara Guruprasad Meduri*
