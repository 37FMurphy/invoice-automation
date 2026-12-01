# Invoice Automation

**An AI-assisted accounts payable pipeline: upload an invoice, get structured data back, and see exactly what needs a human to check.**

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Tests](https://img.shields.io/badge/tests-28%20passing-brightgreen)

Invoices arrive as PDFs and photos in every layout imaginable. This project reads them with a large language model, turns them into typed, validated records, and flags anything that doesn't add up, so a person reviews the exceptions instead of retyping every invoice.

## Features

- **Upload and extract** – drop in a PDF or image and get vendor, dates, PO number, line items, subtotal, tax and total.
- **Math validation** – every line (quantity × unit price), the subtotal, the tax and the total are re-checked to the cent, along with date sanity checks.
- **Review, don't reject** – validation returns a list of issues instead of failing, which mirrors how a real AP team works.
- **Automatic retry** – if the first extraction breaks a rule, the model gets one more attempt with the errors fed back.
- **Try it without a key** – a built-in sample invoice with deliberate mistakes shows the review screen offline.
- **Model evaluation harness** – generate 300 synthetic labeled invoices and score accuracy, cost and latency per model.

## Tech stack

| Layer | Tools |
| --- | --- |
| Web app | FastAPI, Jinja2 templates |
| Extraction | Anthropic API with a strict JSON schema |
| Data model | Pydantic with `Decimal` money fields |
| Storage | PostgreSQL 16 (Docker Compose) |
| Quality | pytest, Ruff, mypy |

## Quick start

```bash
git clone https://github.com/37FMurphy/invoice-automation.git
cd invoice-automation
cp .env.example .env          # add ANTHROPIC_API_KEY to enable uploads
make setup                    # creates .venv and installs dependencies
make db                       # optional: starts PostgreSQL in Docker
make run                      # http://localhost:8000
```

Open <http://localhost:8000/sample> to see the review screen without an API key.

## Running the evaluation

```bash
.venv/bin/python -m evals.generate --count 300              # build labeled test invoices
.venv/bin/python -m evals.run --limit 20                    # score each model on 20 of them
.venv/bin/python -m evals.run --report                      # rebuild the report from saved results
```

Results are written as each invoice finishes, so an interrupted run picks up where it left off.

## Project structure

```
app/        FastAPI app and HTML templates
pipeline/   data model, extraction and validation
evals/      synthetic invoice generator, runner and scorer
db/         database schema
tests/      unit and app tests
```

## Development

```bash
make test     # run the test suite
make lint     # Ruff lint and format check
```

## Author

Built by **Finn Murphy** · [GitHub](https://github.com/37FMurphy)
