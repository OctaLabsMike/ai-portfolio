# Test documents for workflow 02 (cjo)

Fictional client requests (PDF) to upload in the **Client document** form. Together they cover every branch of the workflow. Companies, people and contact details are made up; rates come from the fictional rate card in `skills/cjo/assets/rate-card.xlsx`.

| # | File | Role → rate card | Missing info | Budget | Path through the workflow |
|---|---|---|---|---|---|
| 1 | [01-krenvo-retail-senior-backend-developer.pdf](01-krenvo-retail-senior-backend-developer.pdf) | Senior Backend Developer → `backend_engineer / senior` ✔ | none | client asks for our rate | no review → Pricing form → rate card |
| 2 | [02-talmora-payments-qa-automation-engineer.pdf](02-talmora-payments-qa-automation-engineer.pdf) | QA Automation Engineer (Regular) → `qa_engineer / mid` ✔ | `duration_months` | 900 PLN/day | review form → Margin form (client budget) |
| 3 | [03-bryxel-energy-sap-fico-consultant.pdf](03-bryxel-energy-sap-fico-consultant.pdf) | Senior SAP FICO Consultant → **no match** ✘ | none | client asks for our rate | no review → Pricing form → manual rate or pricing review |

## Expected results

Numbers below were calculated with `skills/cjo/scripts/lookup_rate.py`, so the n8n workflow and the Claude skill must return the same values.

**1 – Krenvo Retail** (2 people × 12 months)

| Pricing form input | Expected `pricing` |
|---|---|
| Rate card, 20% of client rate | `priced`, source `rate_card`, client 1250–1550, candidate 1000–1240, contract 630 000–781 200 PLN |

**2 – Talmora Payments** (3 people, duration missing)

| Form input | Expected result |
|---|---|
| Review form: `duration_months: 9` | `missing_info` empty, `duration_months` = 9 |
| Margin form: 15% of client rate | `priced`, source `client_budget`, client 900, candidate 765, contract 510 300 PLN |

**3 – Bryxel Energy** (1 person × 6 months)

| Pricing form input | Expected `pricing` |
|---|---|
| Rate card, 20% | `pricing_review_required`, reason: position 'Senior SAP FICO Consultant' does not map to any role in the rate card |
| Manual, min 1600, max empty, Client rate, 18% | `priced`, source `manual`, client 1600, candidate 1312, contract 201 600 PLN |
| Skip – pricing review | `pricing_review_required`, reason: pricing skipped |

Notes:
- The exact `position` and `reason` text depend on what the model extracts (for example "SAP FICO Consultant" without "Senior"). The match result does not change.
- The older Baltic Freight brief (`skills/cjo/examples/`) is another no-match case: Senior Data Engineer, start date missing.
