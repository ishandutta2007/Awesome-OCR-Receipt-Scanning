# Awesome-OCR-Receipt-Scanning

# Top OCR Receipt Scanning Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Receipt Capture, Expense Extraction & Self-Hosted OCR Pipelines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **OCR Receipt Scanning**. These tools turn photos and PDFs of receipts into structured data—merchant, date, total, tax, line items—so bookkeepers and expense systems can reconcile spending without manual keying.

**Examples** include Dext, Hubdoc, Expensify, Veryfi, Nanonets, AutoEntry, Shoeboxed, Zoho Expense, QuickBooks Online, Xero Receipt Capture, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence**, led by **Receipt Wrangler**—a self-hosted receipt scanning platform with OCR/AI extraction, expense splitting, and mobile apps . **ReceiptRipper** offers a privacy-first, local-first expense tracker with encrypted receipt storage and envelope budgeting . **OpenReceipts** provides a free, private receipt scanner running entirely on your machine with CSV export . **quadra-core** takes a distinctive arithmetic-validation approach—no ML, no network calls, just Tesseract plus geometry and arithmetic that checks the receipt adds up . The gap versus SaaS is **managed document allowances and accounting-software sync**—Dext and Hubdoc bundle receipt, bill, and statement capture with automated publishing to Xero/QuickBooks, while open-source tools require you to wire the export yourself.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dext](https://dext.com/)**  
  **Practice capture platform** for bookkeepers and small businesses—receipts, bills, and bank statements into the ledger . **Pricing**: Essentials/Advanced quote-based, per client with **10-client minimum**; add-ons like Data health & insights and Commerce Lite at **$7.50/client/month**; annual toggle shows 13% off; 14-day trial no card required . **Strengths**: receipts, bills, and statements all covered; automated publishing to accounting software . **Limitations**: base price quote-based, credit quantities unpublished—first budget is an estimate until quote arrives . **Best for**: bookkeeping practices with a client list clearing the minimum.

- **[Hubdoc (Xero)](https://hubdoc.com/)**  
  **Xero and QuickBooks Online bookkeeping capture**—creates transactions with the source document attached . **Pricing**: **$12/month standalone after 30-day trial**; unlimited usage and multiple collaborators; no document, user, or client limits listed . **Limitations**: narrow—not built for enterprise AP; single-account product on the evidence available—confirm multi-client arrangements before committing . **Best for**: businesses whose books are in Xero or QuickBooks Online wanting one published monthly cost.

- **[Expensify](https://use.expensify.com/)**  
  Expense management with receipt scanning, approval workflows, and reimbursement. Positioned for teams wanting expense reports and receipt capture in one platform.

- **[Veryfi](https://www.veryfi.com/)**  
  **Developer and receipt-heavy workflows**—published per-document rates, API and mobile SDK . **Pricing**: **Free to 100 documents/month**; **Starter $500/month in credits** . **Strengths**: published rates, strong fit for startups through mid-market (1–200 employees) . **Limitations**: per-document model needs volume math—receipts, invoices, and statements carry different rates . **Best for**: developers embedding receipt capture via API.

- **[Nanonets](https://nanonets.com/)**  
  AI-powered document processing with receipt and invoice capture. Positioned for low-commitment starts—push a few dozen real invoices through before talking to sales .

- **[AutoEntry (Sage)](https://www.autoentry.com/)**  
  Data entry automation for accountants—receipts, invoices, and statements captured and published to accounting software. Positioned for practices wanting capture with review controls and source retention.

- **[Shoeboxed](https://www.shoeboxed.com/)**  
  Receipt and expense management with mail-in receipt scanning and digital archiving. Positioned for small businesses wanting physical receipt digitization.

- **[Zoho Expense](https://www.zoho.com/expense/)**  
  Expense reporting with receipt scanning, approval workflows, and accounting integrations. Positioned for Zoho ecosystem users.

- **[QuickBooks Online Receipt Capture](https://quickbooks.intuit.com/)**  
  Receipt capture integrated with QuickBooks Online—photograph receipts and attach to transactions. Positioned for QuickBooks users wanting native receipt scanning.

- **[Xero Receipt Capture](https://www.xero.com/)**  
  Receipt capture integrated with Xero—forward receipts or snap photos, extract data, and attach to transactions. Positioned for Xero users wanting native receipt scanning.

## Open-Source GitHub Projects

- **[Receipt Wrangler](https://github.com/Receipt-Wrangler/receipt-wrangler)**  
  **Self-hosted receipt scanning platform** (AGPL-3.0, v7.1.0) with **OCR or AI extraction** (OpenAI, Gemini, Ollama), expense splitting across groups, per-group permissions, custom fields, email ingestion, and exports . **Web app + iOS/Android apps** . **MCP server** for AI agent access . **Deployment**: community Railway template available—image ~8.2 GB uncompressed, idle memory ~60 MiB after boot . **Limitations**: single replica for app service (volume); OCR is CPU-bound—small instances may return 502 for a few seconds after upload while OCR job competes for CPU . **Best for**: groups or teams wanting a self-hosted receipt scanner with expense splitting and AI provider flexibility.

- **[ReceiptRipper](https://github.com/MichaelWave369/ReceiptRipper)**  
  **Privacy-first, local-first self-hosted expense tracker** (v0.1 MVP) with **OCR receipt scanning** (Pillow + OpenCV + Tesseract), encrypted receipt storage at rest (Fernet + app secret), heuristic receipt parsing (merchant/date/total), rule/keyword categorization + optional localhost Ollama, envelope budgeting, multi-currency, and mobile-first PWA . **Tech**: FastAPI + SQLite backend, React + Vite frontend; Docker Compose one-container self-host deploy . **Privacy**: local processing by default; no third-party OCR/LLM enabled by default; optional Ollama only via localhost URL . **Best for**: privacy-conscious individuals or households wanting a self-hosted expense tracker with encrypted receipt storage.

- **[OpenReceipts](https://github.com/yousef469/OpenReceipts)**  
  **Free, private, open-source receipt scanner** (MIT)—takes a photo of any receipt and extracts merchant, date, total, tax, and line items **all on your own machine** . **Features**: smart detection (crop, perspective correction), OCR extraction, fully editable fields, CSV export, 100% private (no data leaves computer), completely free . **Tech**: Python + FastAPI, OpenCV for image processing, EasyOCR or Tesseract for text extraction, vanilla HTML/CSS/JS frontend . **Deployment**: Docker Compose one command, or Python with EasyOCR (no Tesseract needed) or Tesseract (smaller install) . **Best for**: individuals wanting a zero-cost, zero-cloud receipt scanner with CSV export for accounting software.

- **[quadra-core](https://pypi.org/project/quadra-core/)**  
  **Supermarket till receipt parser** (MIT, v0.2.0)—**no ML model, no network calls**: Tesseract does OCR, then **geometry and arithmetic** do the rest . **Validation-first design**: line totals plus discounts must equal the receipt total, so the parser checks its own work; when sums don't match it re-reads the price column three different ways and looks for prices that make the receipt add up . **Statuses**: `ok` (everything adds up), `review` (usable, but specific fields need human check), `failed` (no items found) . **Money in integer minor units**; unreadable fields are `null`, never guessed . **Profiles** per shop (TOML) with calibration tooling—add a shop by writing a profile and running `calibrate.py` . **Best for**: developers wanting deterministic, arithmetic-validated receipt parsing with explicit review flags—not a general-purpose OCR platform.

- **[invoice2data](https://github.com/invoice2data/invoice2data)**  
  **PDF invoice data extractor** (MIT) with **~215 bundled community templates** and a YAML/JSON template system . **Input readers**: pdfium (default, no system deps), pdftotext (layout-preserving), text, pdfminer, pdfplumber, **tesseract OCR**, ocrmypdf, doctr/paddleocr (local deep-learning OCR), gvision (Google Cloud Vision) . **Output**: CSV, JSON, XML; rename/sort files; Python library `extract_data()` . **Template system**: regex per field, multiple regex per field, static fields, line items/tables plugins . **Best for**: teams processing PDF invoices (not just receipts) wanting template-based extraction with OCR fallback.

- **[Receipt Sorter](https://github.com/Enard52/receipt-sorter)**  
  **Local-first CLI** (MIT) turning a folder of receipts and invoices into a **ledger CSV with provenance on every row** . **Local Gemma model via Ollama** reads documents (vision for images, direct for text invoices); extracts vendor, date, amount, currency, category . **Validation layer**: dates must be real ISO dates, amounts positive, currency 3-letter code, category from fixed list of 12—anything missing/invalid flagged `needs_review`, never guessed . **Duplicates skipped** (same vendor, date, amount, currency) . **Hash-verified toolchain**: model files verified against SHA-256 manifest before use . **Demo**: 15/15 fields correct across 3 fixtures, 0 rows flagged; warm wall time 2m58s for 3 files on 2-CPU VM—**small local models are slow** . **Best for**: developers wanting an auditable local pipeline with provenance and validation discipline—not a real-world accuracy claim.

### Additional Strong Open-Source Options

- **TaxHacker** — Self-hosted AI accounting app for freelancers and small businesses—upload receipt photos/invoices/PDFs, AI extracts product names, amounts, items, dates, merchants, taxes; custom fields with AI prompts; multi-project support; works with OpenAI, Gemini, Mistral, or local LLM (Ollama, LM Studio, vLLM, LocalAI) . **Best for**: freelancers wanting AI-powered receipt extraction with self-hosted accounting and custom extraction prompts.
- **receipt-scanner (sarmakska)** — Next.js starter turning receipt photos into validated JSON using Claude Opus 4.7 vision with structured-output constraints; extracts vendor, date, line items, subtotal/tax/tip/total, currency, payment method; exports CSV (summary/items) and OFX for Xero/QuickBooks/GnuCash; optional Cloudflare R2 storage . **Best for**: developers building expense/bookkeeping products needing a proven OCR baseline with structured JSON output.

**Frameworks for building custom systems**: For a **self-hosted receipt scanner with expense splitting and AI providers**, **Receipt Wrangler** provides web + mobile apps, group permissions, and OCR/AI extraction . For **privacy-first local expense tracking with encrypted storage**, **ReceiptRipper** offers FastAPI + SQLite with Fernet encryption and envelope budgeting . For **zero-cost, zero-cloud receipt scanning with CSV export**, **OpenReceipts** runs entirely on your machine with Docker or Python . For **arithmetic-validated receipt parsing with review flags**, **quadra-core** checks that line items add up and flags discrepancies rather than guessing . For **PDF invoice extraction with template-based regex**, **invoice2data** covers ~215 templates with OCR fallback . For **auditable local pipelines with provenance**, **Receipt Sorter** records source file, model, and timestamp on every ledger row . **No open-source project matches Dext's practice capture with automated publishing to accounting software** or **Hubdoc's Xero/QuickBooks Online sync with unlimited usage** .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Receipt capture vs. invoice extraction vs. expense management are distinct**: OpenReceipts, quadra-core, and Receipt Sorter are **receipt parsers**—they turn photos into structured data . invoice2data is an **invoice extractor**—it processes PDF invoices, not photos . ReceiptRipper and TaxHacker are **expense trackers**—they combine OCR with budgeting and categorization . Receipt Wrangler is a **group expense platform**—it adds splitting and permissions . Dext and Hubdoc are **practice capture platforms**—they publish to accounting software . These solve different problems and are often combined.
- **Local AI models are slow**: Receipt Sorter's demo took **2m58s for 3 files** on a 2-CPU VM—a cold single-image call took ~175 seconds including model load . Small local models trade speed for privacy and zero API cost.
- **quadra-core makes no general accuracy claim**: It is specifically for **supermarket till receipts** with arithmetic validation—it flags `total_mismatch`, `price_missing`, and `price_unconfirmed` rather than guessing . It is not a general-purpose receipt OCR platform.
- **Receipt Wrangler has operational caveats**: Single replica for app service; OCR is CPU-bound—small instances may return 502 for a few seconds after upload while OCR job competes for CPU . The Railway template image is ~8.2 GB uncompressed .
- **Open-source tools require operational ownership**: ReceiptRipper, Receipt Wrangler, and TaxHacker require you to manage servers, databases, backups, and updates. "Free" software still incurs infrastructure and operator time.

---

**Made for bookkeepers, expense-tracking teams, and developers evaluating OCR receipt scanning and self-hosted expense infrastructure.**  
Let's make receipt scanning choices more open, validation-aware, and honestly scoped.
