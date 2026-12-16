# Experiment 1 — Process model selection
Project: Blood Donor Network | Lab date: 9 December 2026

## Aim
Select a suitable software process model for the proposed system.

## Project description
Donors register and update availability; hospitals request blood and reserve stock; blood banks maintain inventory and camps; SMS and maps services support urgent matching.

## Characteristics
| Factor | Rating | Reason |
|---|---:|---|
| Requirement clarity | 4 | Core flows are known |
| Expected change | 3 | Alert and reservation rules may evolve |
| Technical risk | 4 | Matching and duplicate replies |
| Early delivery | 4 | Emergency prototype is useful |
| Feedback | 4 | Sample users can review |
| Documentation | 4 | Privacy and traceability |

## Models and matrix
Waterfall is sequential; V-Model pairs development with testing; Incremental delivers modules; Spiral prioritizes risks; RUP combines iteration and documentation; Scrum delivers short sprints.

| Criterion | Weight | Waterfall | V-Model | Incremental | Spiral | RUP | Scrum |
|---|---:|---:|---:|---:|---:|---:|---:|
| Change | 15 | 1 | 1 | 3 | 4 | 4 | 5 |
| Early release | 20 | 1 | 1 | 4 | 2 | 3 | 5 |
| Feedback | 15 | 1 | 1 | 3 | 4 | 3 | 5 |
| Risk | 25 | 2 | 3 | 3 | 5 | 4 | 3 |
| Team fit | 10 | 4 | 3 | 4 | 2 | 2 | 4 |
| Documentation | 15 | 5 | 5 | 3 | 4 | 5 | 2 |
| Weighted total | 100 | 2.15 | 2.30 | 3.30 | 3.65 | 3.60 | 3.95 |

Weighted score = sum(weight × score)/100. Scrum is selected for early delivery, feedback and flexibility.

## Tailoring
One-week Sprint 0, then two-week sprints. Planning, daily updates, reviews and retrospectives. Maintain backlog, diagrams, tests and risk register.

## Risks and mitigation
1. Missing documentation – update diagrams and tests before marking tasks done.
2. Frequent changes – defer new suggestions to backlog planning.
3. Limited feedback – send short demos with sample records.
4. Integration problems – simulate late SMS and duplicate replies.

## Tools
MS Word and GitHub.

## AI-use declaration
AI assisted with wording, estimates and repository organization; student review is required before submission.
