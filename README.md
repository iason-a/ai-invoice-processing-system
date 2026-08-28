# AI-Powered Invoice Processing & Validation System
### An automation case study — n8n + Claude (Anthropic API)

---

## The Problem

Small businesses receiving supplier invoices as PDFs typically retype them into a spreadsheet by hand — vendor name, invoice number, line items, totals. It's tedious, and worse, manual retyping doesn't catch errors on the invoice itself: a supplier's arithmetic mistake (or something less innocent) can slip straight into the books unnoticed, because the person retyping it is focused on transcription, not verification.

This project builds an automated intake pipeline that extracts structured data from an uploaded PDF invoice, independently recalculates the totals from the line items, and flags anything that doesn't add up — so a human only needs to review the invoices that actually need attention, not every single one.

---

## Architecture

```
InvoiceReceived (webhook, file upload)
        │
        ▼
ExtractInvoiceText (PDF → raw text)
        │
        ▼
ExtractInvoiceData (Claude — structured JSON)
        │
        ▼
ParseInvoiceData (safe JSON parsing, strips markdown fencing)
        │
        ▼
ValidateInvoiceMath
  - checks essential fields are present (vendor, line items, total)
  - independently recalculates subtotal + VAT from line items
  - compares against the invoice's stated totals
        │
        ▼
CheckValidation
   │              │
   ▼ (true)       ▼ (false)
LogValidInvoice   FlagInvoiceForReview
  (both branches log to the same permanent record, with a
   validation_note explaining any failure)
```

**Key design decisions:**

- **Extraction and validation are separate steps.** The AI's job is only to read the invoice and structure the data — it never decides whether the invoice is correct. A plain deterministic calculation, run independently of the AI, does that. This matters: an AI extracting numbers has no reason to notice if those numbers don't actually add up unless something is specifically built to check.
- **"The math checks out" isn't the same as "this is a real invoice."** An early version of the validation logic passed a completely empty extraction (all fields blank, all totals zero) as valid, because zero trivially equals zero. Fixed by adding an explicit check for missing essential fields (vendor name, line items, a non-zero total) before any arithmetic comparison runs at all.
- **Every outcome gets a specific, human-readable reason, not just pass/fail.** A flagged invoice is logged with a `validation_note` explaining *why* — bad arithmetic, missing fields, or a JSON parsing failure are all distinguishable in the log, rather than a reviewer having to re-open the original document to find out what went wrong.
- **Every invoice is logged regardless of outcome.** Both a passing and a failing invoice land in the same permanent record; the validation result is a column to filter on, not a gate on whether something gets recorded at all.

---

## What It Demonstrates

![Structured data extracted from a clean invoice PDF](invoice-extraction.png)

- **Reliable extraction from unstructured PDF text**, including line items, dates, and monetary values, converted into clean structured JSON — even though the AI's response came wrapped in markdown code fencing despite being explicitly instructed not to include it, which the parsing step strips defensively rather than assuming the instruction is always followed.

![Independent validation catching a real discrepancy](invoice-validation-catch.png)

- **Catching an error the AI extraction alone would miss.** A test invoice was deliberately built with a stated total €70.55 higher than its line items and VAT actually sum to. The AI correctly extracted every number exactly as printed — it didn't "fix" or hallucinate around the bad math — and the separate validation step correctly flagged the mismatch based on its own independent recalculation.
- **Distinguishing "wrong invoice" from "not an invoice at all."** Fed a genuinely unrelated PDF (a staff schedule), the extraction step returned syntactically valid but entirely empty JSON. The validation logic initially — incorrectly — treated this as passing, since zero equals zero. Adding an explicit missing-fields check closed that gap, and the system now correctly flags it with a distinct reason ("missing essential invoice fields") rather than the arithmetic-mismatch reason used for genuinely bad math.

![Log showing a passing invoice and two differently-flagged failures](invoice-log.png)

---

## Real Issues Encountered and Fixed

1. **File uploads don't appear in a webhook's JSON body.** Binary/multipart file data lands in a separate binary section of the webhook's output, not the `body` field used for plain JSON payloads — invisible until specifically checked, since the request itself succeeds either way.
2. **AI-extracted JSON arrived wrapped in markdown code fencing** despite explicit instructions not to include any. Fixed by stripping fencing defensively before attempting to parse, and catching (rather than crashing on) any parse failure that still occurs.
3. **A validation check that technically ran without error still gave the wrong answer.** Zero-value data passed a naive "do the numbers match" check by coincidence, since an empty extraction's totals are internally consistent (all zero) even though the extraction itself is meaningless. Caught by deliberately testing a non-invoice document rather than assuming the happy-path tests were sufficient — the same discipline applied to a previous project's "zero matches" edge case, here applied to a numeric validation instead of a retrieval result.

---

## Honest Limitations

- **Tested on typed, machine-generated PDF text**, not scanned or photographed invoices. A real deployment handling scanned paper invoices would need an OCR step before text extraction, since the current pipeline assumes the PDF's text layer is directly readable.
- **Single currency, simple tax structure.** The validation logic assumes one VAT rate and one currency per invoice; multi-currency or multi-rate invoices would need more sophisticated calculation logic.
- **No duplicate detection.** The same invoice uploaded twice would currently be logged twice; a production version would check invoice numbers against existing records before logging.
- **File delivery is manual/test-triggered** for this demonstration, not connected to a real inbox or upload folder; a production version would need a real trigger (an email attachment watcher, a shared folder, or a direct upload form).

---

## Stack

n8n (workflow orchestration) · Anthropic Claude API (PDF text extraction guidance and structured data extraction) · Google Sheets (invoice log)

---

*Related projects: an AI-powered guest inquiry triage system with retrieval-based grounded replies (https://github.com/iason-a/ai-guest-inquiry-triage), and an AI lead scoring and routing system (https://github.com/iason-a/ai-lead-scoring-system) are available in separate repositories.*
