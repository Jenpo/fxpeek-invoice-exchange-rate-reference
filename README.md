# Invoice Exchange Rate Reference Data

Practical examples for teams that need a reference exchange rate for invoice dates, old receipts, ecommerce orders, reimbursements, or month-end reports.

This repository points to FXpeek resources for historical exchange-rate lookup, CSV export, and lightweight API workflows. It is for reporting and spreadsheet reference data only. It is not a broker quote, payment quote, trading signal, tax advice, or accounting advice.

## Useful FXpeek Entry Points

- Invoice and report date lookup: https://fxpeek.com/en/answers/exchange-rate-by-date?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_exchange_rate&utm_content=exchange_rate_by_date
- Currency converter by date: https://fxpeek.com/en/answers/currency-converter-by-date?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_exchange_rate&utm_content=currency_converter_by_date
- Historical exchange-rate API and CSV docs: https://fxpeek.com/en/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_exchange_rate&utm_content=api_csv
- Excel and Google Sheets historical-rate workflow: https://fxpeek.com/en/answers/excel-spreadsheet-historical-rates?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_exchange_rate&utm_content=spreadsheet_answer_hub
- Full historical FX reference report: https://fxpeek.com/en/reports/2026-historical-fx-reference?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_exchange_rate&utm_content=reference_report

## When This Is Useful

- Matching an invoice date to a reference FX rate
- Rebuilding old travel or reimbursement records
- Preparing spreadsheet rows for monthly reporting
- Reconciling ecommerce orders across currencies
- Creating repeatable API or CSV pulls for supported currency pairs

## Practical Use Cases

Real teams reach for invoice-date reference rates in these situations. Each walkthrough ends with the same move: look up the rate **for the actual invoice date**, not today's live quote.

### 1. E-commerce seller reconciling multi-currency orders
A Shopify / Amazon / marketplace seller records sales in USD but reports in EUR (or local currency). For each order, pull the reference rate on the **order date**, apply it to the line total, and keep the source link as an audit trail.

```
1. For each order: note the order date + the currency pair (e.g. USD→EUR).
2. Look up the rate for that date: exchange-rate-by-date.
3. Write rows: order_id, order_date, from, to, amount, reference_rate, converted_amount, source.
4. Keep the FXpeek URL for every row so an auditor can re-verify.
```

### 2. Accountant reconstructing old reimbursements
Employees traveled months ago and receipts are in a foreign currency. Rebuild the reimbursement in the reporting currency using the rate on each **receipt date**, then attach the reference source for the finance approval.

### 3. Freelancer / contractor converting a foreign invoice
You invoiced a client in USD but your accounts are in EUR. Convert using the invoice-date rate (not the payment-date rate) when your policy is invoice-date based, and store the source URL with the invoice record.

### 4. Monthly reporting across supported pairs
A finance operator needs a repeatable, documented rate for every invoice in the period. Use the **CSV/API** workflow to pull all supported pairs at once, then load them into the spreadsheet template — one source, one method, auditable every month.

### 5. Platform marketplace fee and payout reconciliation
Marketplaces settle payouts in one currency while seller dashboards show another. Match each payout batch to the settlement-date reference rate and keep the source for variance review.

> **Rule of thumb:** always record *which date rule you used* (invoice date, payment date, settlement date, or month-end date). The rate must match that rule, and the source URL must be stored with the row.

## Example Spreadsheet Columns

```csv
invoice_id,invoice_date,from_currency,to_currency,amount,reference_rate,converted_amount,source
INV-1001,2026-06-15,USD,IDR,125.00,17809.00,2226125.00,FXpeek reference
```

## Example API Workflow

```bash
curl "https://fxpeek.com/api/rates?from=USD&to=IDR"
```

Use the FXpeek API docs for supported endpoints, CSV workflows, and current production behavior:

https://fxpeek.com/en/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_exchange_rate&utm_content=api_docs

## Localized Starting Points

- Chinese API and CSV docs: https://fxpeek.com/zh/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_exchange_rate&utm_content=zh_api
- Indonesian API and CSV docs: https://fxpeek.com/id/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_exchange_rate&utm_content=id_api
- Vietnamese API and CSV docs: https://fxpeek.com/vi/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_exchange_rate&utm_content=vi_api
- Thai API and CSV docs: https://fxpeek.com/th/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_exchange_rate&utm_content=th_api
- Tagalog API and CSV docs: https://fxpeek.com/tl/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_invoice_exchange_rate&utm_content=tl_api

## Disclaimer

FXpeek provides reference data for reports, spreadsheets, and research workflows. Always verify accounting, tax, and payment requirements with your own finance process and official sources.
