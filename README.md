# RDBScore — Relational Database Design Assessment

Research on the semantically grounded assessment of relational database design, combining deterministic analysis, neural interpretation, and neuro-symbolic reasoning to support explainable and auditable data engineering.

## Overview

Relational schemas capture both explicit structural constraints and implicit design intentions. A syntactically valid schema may still contain unsuitable data types, missing relationships, normalization problems, or inconsistencies with the domain semantics that it is intended to represent.

RDBScore investigates how database design properties can be extracted, reconstructed, and verified through complementary deterministic and AI-based methods. The objective is to identify and explain design defects, support transparent quality assessment, and provide evidence for informed remediation decisions.

The project builds on a sequence of earlier studies on relational schema analysis, semantic data quality, and LLM-assisted SQL remediation. RDBScore is the current research initiative, rather than the title of an earlier publication.

## Methodological Foundation

![Data Quality Assessment and Scoring Methodology: audit request, database connection, metadata extraction, code generation, semantic data quality evaluation, scoring, and audit reporting.](assets/methodology.png)

*Data Quality Assessment and Scoring Methodology — DEXA 2025, Figure 1.*

This methodology provides one of the foundations of RDBScore, connecting database metadata extraction, LLM-assisted code generation, semantic data quality assessment, and scoring to an actionable audit report.

## Research Evolution

### 2025 — Relational Schema Analysis and Data Quality Assessment

The foundational study investigated the generation of analysis code from relational schema metadata using LLMs. The approach assessed structural integrity and data quality across predefined categories, produced quality scores, and suggested improvements.

The study reported experiments involving 255 databases and approximately 10 TB of data, with 51.2% of identified issues reported as resolved by generated analysis and remediation scripts. These are historical study results, not measurements of the current RDBScore approach.

Representative model descriptions, audit reports, and notebooks are available in the [2025 research artifacts](research/vldb2025/).

### DEXA 2025 — Semantic Data Quality Assessment and Scoring

The next study explored the semantic dimensions of data quality, extending assessment beyond syntactic compliance through LLM-assisted interpretation of metadata and data content.

It introduced a customizable scoring mechanism for completeness, accuracy, consistency, validity, and semantic coherence, accompanied by actionable correction suggestions. The reported evaluation across 255 databases illustrates the potential of combining semantic interpretation with automated data-quality assessment.

[Publication](https://doi.org/10.1007/978-3-032-02049-9_15)

### ICSE 2026 — Safe and Explainable SQL Remediation

The most recent study extended database auditing toward a closed-loop remediation process. The framework identifies structural and semantic design issues, generates dialect-aware SQL patches, and evaluates patch validity and safety through syntax checks, referential checks, and non-destructive dry runs.

This work was presented at **LLM4Code 2026**, a workshop associated with ICSE 2026. It provides the basis for investigating how explainable assessment can support verifiable schema evolution.

[Conference paper and official event page](https://conf.researchr.org/details/icse-2026/llm4code-2026-papers/16/LLM-Driven-SQL-Remediation-Towards-Safe-and-Explainable-Code-for-Automated-Schema-Re)

## Current Research: RDBScore

RDBScore focuses on the distinction between **explicit database properties** and **intended design properties** that may not be directly encoded in a schema. Instead of treating an LLM's diagnosis as a sufficient verification procedure, the research investigates complementary assessment strategies.

| Assessment strategy | Research focus |
|---|---|
| **Deterministic Analysis** | Extract explicit schema facts and evaluate properties that can be checked through rules, constraints, and structural inspection. |
| **Neural Interpretation** | Interpret metadata and contextual evidence to identify potentially implicit design intentions and semantic anomalies. |
| **Neuro-Symbolic Reasoning** | Reconstruct intended design properties as explicit propositions and combine them with extracted facts and formal verification procedures. |

The research investigates the traceability of findings to the underlying evidence, reconstructed premises, and applied verification procedures. Model-generated interpretations are distinguished from conclusions established through explicit checks.

### Assessment dimensions

| Level | Scope |
|---|---|
| **L1 — Structural and Syntactic Invariants** | Keys, constraints, data types, nullability, and other explicit design conditions. |
| **L2 — Design Debt and Normalization** | Redundancy, dependency patterns, entity design, and normalization-related issues. |
| **L3 — Query Semantics and Data Integrity** | Semantic relationships, intended referential destinations, query behavior, and integrity conditions. |

These dimensions organize the ongoing research and are not presented as a previously published or independently validated RDBScore benchmark.

## Empirical Foundations

The preceding studies provide complementary evidence for the research trajectory.

| Research | Reported scope and findings |
|---|---|
| **Relational schema analysis (2025)** | 255 databases; approximately 10 TB of data; 51.2% of identified issues reported as resolved. |
| **DEXA 2025** | 255 databases; five data-quality dimensions; semantic coherence reported as the most challenging assessment category. |
| **ICSE / LLM4Code 2026** | 2,700 schemas in the reported SchemaPile experiment; 0.81 issue-detection F1; 92.4% syntactic validity of generated patches. |

The DEXA study reported the following median quality scores and problem resolution rates:

| Data quality dimension | Median score (%) | Problems solved (%) |
|---|---:|---:|
| Completeness | 45 | 65 |
| Accuracy | 38 | 58 |
| Consistency | 52 | 70 |
| Validity | 55 | 62 |
| Semantic coherence | 20 | 68 |

The ICSE study reported 88.6% referential correctness, 95.1% non-destructive dry-run safety, and 82.0% reviewer acceptance of patches without edits. These results are specific to their respective experimental settings. They should not be interpreted as current RDBScore performance or guarantees of safe execution in production.

## Repository Organization

| Path | Contents |
|---|---|
| [assets/](assets/) | DEXA 2025 methodology figure |
| [research/vldb2025/](research/vldb2025/) | Historical research manuscript and representative experimental artifacts |
| [research/vldb2025/models/](research/vldb2025/models/) | Relational schema descriptions |
| [research/vldb2025/notebooks/](research/vldb2025/notebooks/) | LLM-assisted assessment notebook and prototype code |
| [research/vldb2025/reports/](research/vldb2025/reports/) | Example model audit reports |

## Publications and Research Artifacts

### LLM-Driven SQL Remediation: Towards Safe and Explainable Code for Automated Schema Refactoring

Antony Seabra de Medeiros, Claudio Cavalcante, Nicolaas Ruberg, and Sergio Lifschitz. LLM4Code, ICSE 2026.

[Official conference page and paper](https://conf.researchr.org/details/icse-2026/llm4code-2026-papers/16/LLM-Driven-SQL-Remediation-Towards-Safe-and-Explainable-Code-for-Automated-Schema-Re)

### AI-Driven Semantic Data Quality Assessment and Scoring for Relational Databases

Antony Seabra, Claudio Cavalcante, Nicolaas Ruberg, and Sergio Lifschitz. DEXA 2025, pp. 199–206.

[Publication — DOI: 10.1007/978-3-032-02049-9_15](https://doi.org/10.1007/978-3-032-02049-9_15)

Publisher-reported impact: 678 accesses and 5 citations (snapshot recorded on 27 December 2026; counts may change). These are publisher metrics, not GitHub traffic statistics.

### Automated Code Generation for Relational Database Analysis and Data Quality Assessment using Large Language Models

Antony Seabra, Claudio Cavalcante, Nicolaas Ruberg, and Sergio Lifschitz. Research manuscript, 2025 (VLDB research).

[Manuscript](research/vldb2025/VLDB_2025.pdf) · [Research artifacts](research/vldb2025/)

## Citation

When citing the research foundations, please use the corresponding publications above. RDBScore consolidates and extends these studies as an ongoing research initiative.
