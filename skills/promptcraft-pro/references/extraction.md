# Pattern: data extraction and structured output

Use when the prompt must turn unstructured input (invoices, emails, forms,
logs) into structured data a program will consume.

## Rules

- Give an explicit schema: field names, types, and which fields are
  required. Prefer a JSON Schema or a typed example over prose.
- Enumerate allowed values for categorical fields (enums) and say what to
  do with a value outside the list: map it, null it, or flag it — pick one.
- Define null handling: missing or unreadable fields become `null`, never a
  guessed value, an empty string, or a plausible default.
- Say "output only the JSON object, no prose, no code fences" if a parser
  consumes it directly; otherwise state the exact wrapper expected.
- Separate extraction from inference: extract what is present; put derived
  or calculated values in clearly named separate fields, or forbid them.
- Include one worked example with a missing field so the null behavior is
  demonstrated, not just described.

## Before

> Extract the invoice details as JSON.

## After

> Extract fields from the invoice text between the markers. Output only a
> JSON object matching this schema, with no prose and no code fences:
>
> ```json
> {
>   "invoice_number": "string or null",
>   "issue_date": "YYYY-MM-DD or null",
>   "currency": "one of: USD, EUR, JOD, other, or null",
>   "total": "number or null",
>   "vendor_name": "string or null"
> }
> ```
>
> Rules: use `null` for any field that is missing or unreadable; never
> guess. If the currency is not USD, EUR, or JOD, use `"other"`. Do not
> calculate totals that are not printed. Example: an invoice with no issue
> date produces `"issue_date": null`, not today's date.
>
> <<<INVOICE
> {invoice_text}
> INVOICE>>>

## Test cases

| # | Input | Expected behavior | Failure condition |
| --- | --- | --- | --- |
| 1 | Complete invoice | All fields filled, valid JSON | Any prose outside the JSON |
| 2 | Invoice missing a date | `"issue_date": null` | An invented or default date |
| 3 | Currency not in the enum | `"currency": "other"` | A currency code outside the enum |
