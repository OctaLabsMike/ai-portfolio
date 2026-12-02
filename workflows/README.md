# n8n workflows

## 02 – Job order creation from document (cjo)

**Status:** in progress · n8n 2.47 (self-hosted, Docker Compose)

A recruiter uploads a client's request (PDF). The workflow extracts the requirements, asks a human only about what is missing, prices the role from a shared Excel rate card and returns a job order ready for an ATS.

The same process exists as a Claude skill ([`skills/cjo/`](../skills/cjo/)). Both read the **same** rate card (`skills/cjo/assets/rate-card.xlsx`) and return the same numbers.

### Flow

```
Client document (form, PDF) → Extract: PDF → Basic LLM Chain → Check required → If (missing?)
   ├─ yes → Prepare review → Wait (review form) → Merge answers ─┐
   └─ no  → Normalize ───────────────────────────────────────────┴→ Requirements – final
Requirements – final → Read rate card → 4 × Extract (sheets) → Merge sheets → Rate lookup → Form link → Budget usable?
   ├─ no  (client asks for our rate) → Pricing form → Price → Job order – priced
   └─ yes (usable client budget)     → Margin form → Price            (planned)
```

### Nodes

**1. Input**

| Node | Type | What it does |
|---|---|---|
| Client document | n8n Form Trigger | Starts the workflow. One required *File* field, PDF only. |
| Extract: PDF | Extract from File (PDF) | Turns the uploaded PDF into plain text (`text`). The binary field name is taken with `{{ Object.keys($binary)[0] }}`, so it does not depend on the form field label. |

**2. Extraction and validation**

| Node | Type | What it does |
|---|---|---|
| Basic LLM Chain | LLM chain | Prompt with formatting rules (ISO dates, one `work_mode` value, skills without languages, alternatives kept as one item). Reads `{{ $json.text }}`. |
| Anthropic Chat Model | Chat model | Claude Haiku 4.5, temperature 0, max 1024 tokens. |
| Structured Output Parser | Output parser | Forces the fixed JSON schema (same fields as in the skill). |
| Check required | Code | Rule-based check of required fields. Adds anything the model left empty to `missing_info`, so validation does not depend on the model. `client_budget` is not required: empty means "the client asks for our rate". |
| If | If | `missing_info` not empty → human review, otherwise → Normalize. |

**3. Human review**

| Node | Type | What it does |
|---|---|---|
| Prepare review | Set | Stores the form link (`$execution.resumeFormUrl`) as `review_url`. |
| Wait | Wait (form) | Review form: one question per missing field, answers as `field: value`. |
| Merge answers | Code | Parses the answers, fills the fields, keeps unanswered items in `missing_info` and writes an audit trail to `human_review`. |
| Normalize | Code | Same output shape when nothing was missing (`human_review: null`). |
| Requirements – final | No Op | One point where both branches meet. |

**4. Price**

| Node | Type | What it does |
|---|---|---|
| Read rate card | Read/Write Files | Reads `rate-card.xlsx`, mounted read-only from `skills/cjo/assets` (see `n8n/docker-compose.yml`). n8n 2.x only reads files from `~/.n8n-files`. |
| Extract: rates / role_aliases / seniority_map / settings | Extract from File (XLSX) | One node per sheet. |
| Merge sheets | Merge (append, 4 inputs) | Collects all rows so Rate lookup can run once. |
| Rate lookup | Code | Port of `cmd_lookup` from `lookup_rate.py`: position → role (aliases by priority and length), seniority → level, role × level → rate range. Same Unicode word matching as Python. Also parses `client_budget` (PLN per day only) and prepares the text shown in the pricing forms. |
| Form link | Code | Puts the signed form link (`$execution.resumeFormUrl`, includes `?signature=`) into `form_url` and logs it to the browser console during manual runs. |
| Budget usable? | If | `client_budget_parsed.ok` – is the client's budget a daily PLN rate? |
| Pricing form | Wait (form, 48 h) | Rate source (Rate card / Manual / Skip), manual rate and basis, margin type and value. |
| Price | Code | Port of `cmd_price`: applies the margin, calculates candidate rate and contract value (rate × working days × months × headcount), rounds like Python `round()`. Returns `pricing` in the skill's schema; anything that cannot be priced becomes `pricing_review_required` with a reason. Empty number fields arrive from n8n forms as 0 and are treated as "not given". |
| Job order – priced | No Op | End of the current version. |

### Design choices
- **The model extracts, code decides.** Validation, rate lookup and arithmetic are plain code, so results are reproducible and auditable.
- **One rate card for the skill and the workflow.** The Excel file is mounted into the container, not copied.
- **A human fills the gaps.** Missing data and the choice of rate source and margin are never guessed.
- **Safe fallback.** A timeout, an empty field or a role outside the rate card ends in `pricing_review_required`, never in an invented rate.

### Differences from the Claude skill

| | Claude skill | n8n workflow |
|---|---|---|
| Input | pasted text, .docx, .pdf | PDF upload |
| Rate sources | rate card, market check (job boards), manual, client budget | rate card, manual, client budget (no market check) |
| Questions | interactive questions in chat | n8n forms |
| Output | HTML job order | `pricing` JSON (HTML job order planned) |

### Testing

Test documents with expected results: [`test-documents/`](test-documents/).

In manual runs the second form does not open by itself: copy `FORM URL: …` from the browser console (F12) and open it. The link includes `?signature=`; since n8n 2.x a link without it is rejected.

### Roadmap
1. Replace the Wait forms with multi-page Form nodes, so the review and pricing pages follow the upload in one browser tab.
2. Margin form for the client-budget branch.
3. HTML job order and POST to a mock ATS (separate Webhook workflow).

### Files
- `02-requirements-extraction.json` – workflow export (import via *Workflows → Import from file*)
- `test-documents/` – fictional client PDFs and expected results
