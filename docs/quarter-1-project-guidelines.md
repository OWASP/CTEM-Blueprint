# OWASP CTEM Blueprint — Quarter 1 Project Guidelines

**Version 0.1 Draft — Foundation.** Recovered Markdown adaptation of the original project-provided Word document, `OWASP_CTEM_Blueprint_Quarter_1_Project_Guidelines.docx` (14 pages, October 2026). This is a historical planning baseline, not a record of approval. The original metadata stated Incubator, documentation project, Apache 2.0, `main` and `quarter1`. The observed repository uses `master` and `quarter1-poc`; confirm branch targeting and licensing with leadership. This adaptation does not relicense material.

## 1. Purpose
Create a clean, reviewable, community-ready documentation foundation, not the complete CTEM framework.

## 2. Objectives
Complete OWASP onboarding; confirm leadership and ownership; establish the repository; create initial documentation; define Web, API, Mobile and AI/LLM scope; publish proposed framework and five-phase lifecycle, governance and contribution guidance, responsible AI principles and reference architecture; prepare for community review.

## 3. Scope
Q1 includes README, license, contributing, conduct, governance, roadmap, introduction, framework, lifecycle, scope, responsible AI, glossary, reference architecture, CI/CD architecture and diagram placeholder. Excluded: final CTEM Top 10, full Web/API/Mobile/LLM mappings, complete playbooks, CI/CD automation, dashboard/policy/telemetry schemas, tooling and v1.0.

## 4. Branching
Original plan: `quarter1` → `main` following review; Q2 taxonomy/mappings/guides; Q3 tooling/mobile/AI/edge/schemas/dashboards; Q4 v1.0/use cases/community review. Current candidate: reconciled Q1 review branch → `master` by PR only. Do not merge without approval. For contributions, use scoped branches and DCO sign-off per [CONTRIBUTING](../CONTRIBUTING.md).

## 5. Repository structure
Root foundation files, `docs/` for methodology, `architecture/` for conceptual design and diagrams; keep later-quarter directories clearly labelled. See [README](../README.md).

## 6. Deliverables
| Area | Required documents |
|---|---|
| Foundation | [README](../README.md), [LICENSE](../LICENSE), [contributing](../CONTRIBUTING.md), [conduct](../CODE_OF_CONDUCT.md), [governance](../GOVERNANCE.md), [roadmap](../ROADMAP.md), this guideline |
| Methodology | [Introduction](introduction.md), [framework](ctem-framework.md), [lifecycle](ctem-5-phase-lifecycle.md), [scope](scope.md), [AI](responsible-ai-use.md), [glossary](glossary.md) |
| Architecture | [Index](../architecture/README.md), [reference](../architecture/ctem-reference-architecture.md), [CI/CD](../architecture/ctem-ci-cd-architecture.md), [placeholder](../architecture/diagrams/placeholder.md) |

## 7. Documentation standards
Clear headings, short paragraphs, lists, tables, Mermaid where useful; lowercase hyphenated names and professional, neutral language. Avoid unverified claims, promotional copy, uncontrolled attack instructions and offensive tooling language. Prefer defensive validation, control effectiveness, human review, responsible AI, continuous exposure management and evidence-based remediation.

## 8. CTEM scope
Web, APIs, mobile, AI/LLM, security controls, CI/CD, edge protection, logs and telemetry, monitoring, remediation and governance.

## 9. Five-phase lifecycle
| Phase | Original proposed purpose |
|---|---|
| Scope | Define assets, applications, components and controls in scope. |
| Discover | Identify attack surface, misconfigurations, weak controls and potential paths. |
| Validate | Assess whether exposures are realistically exploitable or operationally meaningful. |
| Prioritize | Rank by likelihood, impact, exploitability, business context and control effectiveness. |
| Mobilize | Remediate, retest, regress and improve continuously. |

This is the Blueprint adaptation. See [canonical lifecycle](ctem-5-phase-lifecycle.md) for conventional order, preliminary triage and safe boundaries.

## 10. Responsible AI
Allowed: hypotheses, drafting, reasoning, sanitized signal summaries, remediation guidance, mapping and explanations. Restricted: attack execution, autonomous enforcement, automatic production remediation, uncontrolled exploit automation, replacement of human review, risk acceptance and unauthorized testing. All AI-assisted work needs human review.

## 11. Architecture
Connect applications, APIs, mobile and AI systems, pipelines, WAF/edge, bot protection, API gateways, logs, SIEM/monitoring, future scoring/dashboards/metrics, remediation and human governance. Include at least one Mermaid reference architecture. Design must be vendor-neutral, defensive, human-reviewed, evidence-based and continuously reassessed across domains.

## 12. Governance
Define leader/contributor roles, review, PRs, issue management, release planning, decisions and community participation. Leaders maintain direction, quality, OWASP alignment, releases, community and neutral/defensive purpose. Contributors follow conduct, submit focused changes, cite sources, respect feedback, avoid promotion and unsafe testing. Proposed rules require adoption.

## 13. Contributions
Documentation, framework, architecture, glossary, AI and lifecycle improvements, reviews and issues are welcome. PRs should explain changes, link issues, be focused, use Markdown and receive review before merge. Suggested title prefixes: docs, architecture, governance.

## 14. Issue management
Track gaps, architecture, roadmap, review feedback, community suggestions, broken links, formatting and later milestones. Suggested labels: documentation, architecture, governance, good first issue, help wanted, quarter1–quarter4, review-needed, roadmap. Examples: framework, lifecycle, AI guidance, reference architecture, README and glossary.

## 15. Acceptance criteria
Required files and substantive drafts exist; purpose, license notices, contribution and conduct, governance, roadmap, framework, lifecycle, scope, AI and architecture are documented; Q1 PR is reviewable. Original checklist was pending; use the current [acceptance checklist](q1-completion-checklist.md) rather than inferring approval.

## 16. Review checklist
Confirm all documents in section 6, Markdown headings and Mermaid rendering, no vendor promotion or unsafe instructions, defensive community language, and pushed branch. Verify evidence and mark separately from leader approval.

## 17. Closure PR
Proposed title: Add Quarter 1 foundation documentation and project structure. Include summary, foundation documents and Q1 scope; request Markdown, OWASP alignment, scope, neutrality, architecture and contribution readiness review.

## 18. Completion definition
Foundation documents, scope, framework, lifecycle, AI guidance, architecture, governance and contributions are defined; Q1 reviewed; integration PR approved and merged by an authorized maintainer. No completion is inferred from file creation alone.

## 19. Future-quarter handover
Q2 draft Top 10, Web/API/Mobile/LLM mappings, initial scoring, Web/API playbooks, CI/CD examples. Avoid overloading Q1 with unfinished Q2 work; placeholders are only planning aids. See [recovered roadmap](../ROADMAP.md) for Q2–Q4.

## 20. Summary
A professional, reviewable foundation explains what CTEM is, why it exists, scope, participation, lifecycle, bounded AI and conceptual links to security controls, pipelines, telemetry and remediation. Later quarters build on this foundation.
