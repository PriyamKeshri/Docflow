<p align="center">
  <img src=".github/assets/banner.svg" alt="DocFlow: documents in, validated data out">
</p>

<p align="center">
  <a href="https://github.com/PriyamKeshri/Docflow/actions/workflows/ci.yml"><img src="https://github.com/PriyamKeshri/Docflow/actions/workflows/ci.yml/badge.svg" alt="CI status"></a>
  <img src="https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white" alt="n8n">
  <img src="https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white" alt="Docker Compose">
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#see-it-in-action">Example</a> ·
  <a href="#api">API</a> ·
  <a href="#evaluation">Evaluation</a> ·
  <a href="#deployment">Deployment</a>
</p>

DocFlow turns invoices, bank statements and resumes into structured, validated records.
Documents arrive by email, webhook or a watched folder. DocFlow reads them, scans included,
extracts the fields with an LLM, checks that the numbers add up, stores the result, and tells
someone on Slack or email when a document needs a human.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PriyamKeshri/Docflow/HEAD/.github/assets/pipeline-dark.svg">
  <img alt="DocFlow pipeline: an email inbox, a webhook, a watched folder and a nightly batch feed ingest, extract and validate; results go to PostgreSQL, Google Sheets, a review queue and Slack or email" src="https://raw.githubusercontent.com/PriyamKeshri/Docflow/HEAD/.github/assets/pipeline-light.svg">
</picture>

## Highlights

- **Four ways in, one pipeline.** An n8n webhook, an IMAP inbox, a watched folder and a
  nightly batch from GitHub Actions all run the same code path.
- **Text PDFs and scans.** pdfplumber reads the text layer. Pages without one are rasterised
  and read with Tesseract, and OCR confidence feeds into the review decision.
- **Typed extraction.** One LLM call (Claude or Gemini) classifies the document and returns
  JSON that must match a Pydantic schema. An invalid reply is retried once with the errors.
- **Checks its own work.** Totals, balances, dates and required fields are validated. Failed
  checks, low confidence or poor OCR send the document to a review queue.
- **Safe to re-run.** Files are deduplicated by SHA-256 and kept, so the nightly batch can
  retry failures and any document can be reprocessed.
- **Measured.** An evaluation harness reports field-level accuracy, latency and cost per
  document on 38 labelled documents.

## Quick start

```bash
git clone https://github.com/PriyamKeshri/Docflow.git && cd Docflow
cp .env.example .env   # add an LLM API key, DOCFLOW_API_KEY and N8N_ENCRYPTION_KEY
make up                # API on :8000, n8n on :5678, PostgreSQL and the folder watcher
make n8n-import        # imports the n8n workflows, unpublished
```

In n8n at http://localhost:5678, create the owner account, then open **DocFlow Notify** and
**DocFlow Intake** and click **Publish** on each. Their email nodes ship disabled; to use them,
add an SMTP or IMAP credential and enable the node. Then send it a document:

```bash
curl -F "file=@eval/dataset/docs/inv-02.pdf" http://localhost:5678/webhook/docflow-intake
cp eval/dataset/docs/bank-01.pdf data/inbox/
```

> [!TIP]
> No API key yet? Set `DOCFLOW_LLM_PROVIDER=fake` to run the whole stack offline. Nothing is
> extracted, so every document lands in the review queue.

<details>
<summary><b>Run it without Docker</b></summary>
<br>

Requires Python 3.11+ and Tesseract (`brew install tesseract` or `apt install tesseract-ocr`).

```bash
make install
export DOCFLOW_DATABASE_URL=sqlite:///./docflow.db ANTHROPIC_API_KEY=...
.venv/bin/docflow process eval/dataset/docs/inv-01.pdf --show-data
.venv/bin/docflow serve   # interactive API docs at http://localhost:8000/docs
```

</details>

## See it in action

[`inv-06.pdf`](eval/dataset/docs/inv-06.pdf) is a scanned invoice from the evaluation set. Its
subtotal, tax and shipping add up to 13,865.38, but the printed total is 13,965.38.

```bash
curl -H "X-API-Key: $DOCFLOW_API_KEY" -F "file=@eval/dataset/docs/inv-06.pdf" \
     http://localhost:8000/v1/documents
```

DocFlow reads the scan, extracts the fields, catches the mismatch and holds the invoice for
review (response trimmed):

```jsonc
{
  "id": "25e4bdff-2577-4538-a989-8e5ed458c7a1",
  "status": "needs_review",
  "doc_type": "invoice",
  "data": {
    "invoice_number": "KP29094",
    "vendor_name": "Harrow Field Consulting Ltd",
    "invoice_date": "2025-10-13",
    "currency": "GBP",
    "subtotal": 11492.84,
    "tax": 2298.57,
    "shipping": 73.97,
    "total": 13965.38
    // … addresses, due date, payment terms and four line items
  },
  "issues": [
    {
      "code": "totals_mismatch",
      "message": "subtotal 11492.84 - discount 0.00 + tax 2298.57 + shipping 73.97 = 13865.38, but total is 13965.38",
      "severity": "error",
      "field": "total"
    }
  ]
  // … confidence, OCR details, tokens, cost and latency
}
```

A reviewer can then approve it with the corrected total. `corrected_data` replaces the whole
invoice object, so this starts from the extracted one (`$ID` is the `id` above):

```bash
curl -s -H "X-API-Key: $DOCFLOW_API_KEY" http://localhost:8000/v1/documents/$ID \
  | jq '{action: "approve", corrected_data: (.data + {total: 13865.38})}' \
  | curl -H "X-API-Key: $DOCFLOW_API_KEY" -H "Content-Type: application/json" -d @- \
         http://localhost:8000/v1/documents/$ID/review
```

## Extracted fields

| Type | Fields |
| --- | --- |
| Invoice | number, vendor (name, address, tax id), customer (name, address), issue and due dates, currency, subtotal, discount, tax, shipping, total, payment terms, line items |
| Bank statement | bank, account holder, last 4 digits of the account, period, currency, opening and closing balance, total credits and debits, transactions with running balance |
| Resume | name, email, phone, location, skills, experience, education |

Anything else is classified as `other` and sent to review.

## Validation and review

| Check | Severity |
| --- | --- |
| Required fields present; dates are valid | error |
| Invoice: line items add up to the subtotal; subtotal − discount + tax + shipping = total | error |
| Statement: opening balance + transactions = closing balance; period start before end | error |
| Invoice: quantity × unit price per line, due date after issue date, tax-inclusive totals | warning |
| Statement: running balances, credit and debit totals, transaction dates within the period | warning |
| Resume: email and phone format, experience dates in order | warning |

A document's confidence is the lowest model confidence among its required fields, scaled
down when OCR quality is poor. It goes to review (`needs_review`) when any error fires or its
confidence is below the threshold (0.80 by default); otherwise it is `accepted`. Reviewers
approve or reject it through the API, optionally with corrected fields, which are validated
against the same schema and stored alongside the original extraction.

## API

All `/v1` routes require an `X-API-Key` header. Interactive docs are served at `/docs`.

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Database status, provider and model |
| `POST` | `/v1/documents` | Upload a file (`file`, optional `doc_type` hint and `source`). Re-uploading the same bytes returns the existing record |
| `GET` | `/v1/documents` | List, filtered by `status` and `doc_type` |
| `GET` | `/v1/documents/{id}` | Extracted data, issues, field confidence, cost and latency |
| `POST` | `/v1/documents/{id}/review` | Approve or reject, optionally with `corrected_data` |
| `POST` | `/v1/documents/{id}/reprocess` | Run the stored original through the pipeline again |
| `POST` | `/v1/batch/run` | Process the inbox, retry failures, finish pending Sheets exports |
| `GET` | `/v1/reports/summary` | Counts, cost, latency, failures and review queue for the last N hours |

## Configuration

Settings are environment variables; [`.env.example`](.env.example) lists all of them. The
only external key you need is `ANTHROPIC_API_KEY` or `GEMINI_API_KEY`. `DOCFLOW_API_KEY`,
`DOCFLOW_NOTIFY_SECRET` and `N8N_ENCRYPTION_KEY` are secrets you choose, for example with
`openssl rand -hex 32`. Slack, SMTP, IMAP and Google Sheets credentials are only needed for
those features.

| Variable | Default | Notes |
| --- | --- | --- |
| `DOCFLOW_LLM_PROVIDER` | `claude` | `claude`, `gemini` or `fake` |
| `DOCFLOW_CLAUDE_MODEL` / `DOCFLOW_GEMINI_MODEL` | `claude-opus-5-5` / `gemini-2.5-flash` | |
| `DOCFLOW_DATABASE_URL` | `sqlite:///./docflow.db` | `DATABASE_URL` is also accepted |
| `DOCFLOW_API_KEY` | unset | Required header value for `/v1` routes |
| `DOCFLOW_REVIEW_CONFIDENCE_THRESHOLD` | `0.80` | |
| `DOCFLOW_NOTIFY_WEBHOOK_URL` | unset | The n8n notify webhook |
| `DOCFLOW_NOTIFY_ON` | `issues` | `all`, `issues` or `none` |
| `DOCFLOW_SHEETS_ENABLED` | `false` | Also set the spreadsheet id and a service-account key |

## Evaluation

```bash
make eval   # runs the labelled set against the real API and updates the results below
```

<!-- EVAL:START -->
> [!NOTE]
> No results yet. Run `make eval` with an API key to fill in this section.
<!-- EVAL:END -->

- **Field-level accuracy** is the share of labelled fields extracted correctly, including
  fields that should be empty. A list such as line items counts only if every item matches.
- **Latency** is ingest plus extraction time per document; **cost** comes from the token
  counts returned by the API.
- **Flagged when wrong** is the share of documents with at least one wrong field that were
  sent to review; **flagged when right** is the share of fully correct documents sent there
  anyway.

`docflow eval` also takes `--model`, `--effort`, `--type` and `--limit`, and keeps every run
in `eval/results/runs/` so models can be compared.

### Dataset

[`eval/dataset`](eval/dataset) holds 38 labelled documents: 14 invoices, 12 bank statements
and 12 resumes in US, UK, German and Indian formats. Twelve are degraded scans that go
through OCR, two statements span two pages, two invoices carry a wrong printed total that
validation should catch, and one resume hides a prompt-injection line.

They are generated by [`eval/generate_dataset.py`](eval/generate_dataset.py), so the labels
are exact and contain no real personal data. To add real documents:

```bash
.venv/bin/docflow label path/to/document.pdf
```

This copies the file into the dataset and writes a draft label from the model. Correct
every field by hand, set `"verified": true`, and use `docflow eval --verified-only` to
score only checked labels.

## Deployment

**Linux VM.** Put `DOCFLOW_DOMAIN` and `N8N_DOMAIN` in `.env`, point both at the VM, and run
`make up-prod`. The production overlay adds Caddy for HTTPS and exposes only ports 80 and 443.

**Render.** [`render.yaml`](render.yaml) deploys the API with managed PostgreSQL and a
persistent disk. Run n8n separately and set `DOCFLOW_NOTIFY_WEBHOOK_URL` to its notify webhook.

**Nightly batch.** [`nightly.yml`](.github/workflows/nightly.yml) calls `/v1/batch/run` at
02:00 UTC using the `DOCFLOW_API_URL` and `DOCFLOW_API_KEY` repository secrets. If the API
isn't reachable from the internet, publish the **DocFlow Nightly Batch** n8n workflow instead.

## Development

```bash
make test   # pytest, no network access needed
make lint   # ruff
```

CI runs ruff and the test suite against PostgreSQL with Tesseract installed on every push,
then builds the Docker image. Model calls are replaced by fakes in tests.

## Design notes

- **OCR before the LLM.** pdfplumber and Tesseract are cheap and deterministic, the text is
  stored for re-runs, and OCR confidence feeds the review decision.
- **One call, typed output.** Every schema field is required but nullable, so the model
  decides on each one. Dates and amounts are normalised by Pydantic, so an odd value
  becomes a review issue instead of a lost document.
- **Arithmetic over self-reported confidence.** Totals and balances catch the misread digit
  or flipped sign that a model reports with high confidence.
- **Idempotent intake.** Files are keyed by SHA-256, so a document arriving by both email
  and webhook is processed once, and originals are kept for retries.
- **Untrusted input.** Document text is delimited and the model is told to ignore
  instructions inside it; Sheets rows are written as raw values to prevent formula
  injection; only the last four digits of account numbers are stored.

## Limitations

- Tables are created on start-up; add Alembic migrations before changing the schema.
- Extraction runs inside the request. Higher volumes need a job queue.
- Stored originals and extracted text can contain personal data and need a retention policy.

## Project layout

```
Docflow/
├── src/docflow/          API, pipeline, ingest, extractors, schemas, validation, storage, alerts
│   └── evaluation/       eval runner, scoring and report
├── eval/                 dataset generator and labelled dataset
├── n8n/workflows/        intake, notify and nightly batch workflows
├── deploy/               production Compose overlay and Caddyfile
├── tests/                unit and integration tests
└── .github/workflows/    CI, nightly batch and on-demand eval
```
