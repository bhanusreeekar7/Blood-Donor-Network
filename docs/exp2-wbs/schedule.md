# Schedule
| Package | Days | Predecessors |
|---|---:|---|
| 1.1 | 2 | — |
| 1.2 | 3 | 1.1 |
| R0 | 0 | 1.2 |
| 2.1 | 5 | R0 |
| 2.2 | 4 | 2.1 |
| 3.1 | 4 | R0 |
| 3.2 | 6 | 3.1 |
| R1 | 0 | 2.2, 3.2 |
| 2.3 | 5 | R1 |
| 3.3 | 5 | R1 |
| 4.1 | 4 | R1 |
| 4.2 | 6 | 4.1 |
| R2 | 0 | 2.3, 3.3, 4.2 |
| 5.1 | 7 | R2 |
| 5.2 | 3 | 5.1 |
| R3 | 0 | 5.2 |

Critical path: 1.1 → 1.2 → R0 → 3.1 → 3.2 → R1 → 4.1 → 4.2 → R2 → 5.1 → 5.2 → R3 (35 working days).

Resources: Product/QA 9 days; Client 17; Services 15; Data/DevOps 13. These are planned roles.
