---
name: weekly-report-xlsx
description: >-
  Use when preparing a recurring weekly work report in an existing Excel
  template, validating it, and drafting a message for user review.
---
# weekly-report-xlsx

Prepare a weekly work report using the user's supplied notes and an existing spreadsheet template. Keep the report accurate, preserve the workbook's layout, and obtain approval before any external delivery.

## Safety and privacy

- Treat work notes, screenshots, and workbook contents as private. Include only the minimum information needed for the report; never publish them to a public repository or unrelated recipient.
- Do not copy customer, employer, employee, project, account, contact, or infrastructure identifiers into reusable templates or examples. Replace them with neutral placeholders when documentation is needed.
- Never invent or infer work performed, completion percentages, hours, task identifiers, or next-week plans. Leave unknown fields blank or mark them for the user.
- Do not expose credentials, tokens, personal file paths, email addresses, or internal service details in report content, logs, commits, or messages.
- Sending or uploading a report is an external side effect. Show the final workbook summary and message draft to the user first; proceed only after explicit approval.

## Workflow

### 1. Inspect the input and template

- Identify the reporting period from the user's instructions; do not assume a standard workweek when holidays or partial weeks may apply.
- Locate the most recent approved workbook or the exact template the user specifies. Avoid broad directory scans if the storage provider is slow; use explicit paths.
- Inspect workbook sheets, headings, populated rows, formulas, styles, merged cells, comments, and date conventions before editing.
- Determine how the workbook stores text and dates (for example, inline strings versus shared strings) before choosing an editing method.
- Preserve the template's formatting and workbook features. Avoid round-tripping through libraries that may discard comments, drawings, styles, or other workbook parts unless verified safe.

### 2. Reconcile report content

- Transcribe user-provided text faithfully. For screenshots, inspect the whole image and then zoom into ambiguous rows or values; verify dates, hours, identifiers, and names against the image rather than guessing.
- Ask about genuine ambiguities in one concise batch. Do not silently correct uncertain wording or identifiers.
- Use defaults only when the user has explicitly established them for this workflow. Never create descriptions of daily work on the user's behalf.
- Put each workday on its intended row and separate multiple entries using the template's convention.
- Calculate and report the weekly hours total. Flag apparent duplicates, impossible values, and unclear text for review.
- Carry forward a prior plan only when the user has authorized that default; otherwise leave the field open for user input.

### 3. Build a review copy

- Work on a new output file; do not overwrite an approved or previously submitted report.
- Change only the intended cells. Keep formulas, styles, merged regions, comments, and unrelated workbook parts intact.
- Use the template's date format and file-naming convention, with the period end date determined from the user's stated period.
- After generation, read the workbook back and verify the reporting dates, all entries, hours, plan, formulas, and formatting against the source and user-provided notes.
- Run available spreadsheet integrity/schema checks. If a validation fails, do not present the workbook as ready.

### 4. Present for approval

Show the user:

- The reporting period and output file.
- A concise summary of changed fields and the total hours.
- Any unresolved or suspicious values.
- The workbook itself, when the chat supports file attachments.

Ask the user to review the workbook before preparing external delivery. Do not send it yet.

### 5. Draft and deliver only after approval

- Prepare a draft with the exact recipient, subject, message, and attachment clearly shown.
- Do not guess recipients or add recipients, copies, or extra wording without authorization.
- Send or upload only after the user explicitly approves both the workbook and the delivery details.
- After delivery, verify the result using the destination's read-back mechanism. If delivery reports an error, check the destination for an existing copy before retrying to avoid duplicates.
- Remove temporary drafts or generated files containing private data when no longer needed, subject to the user's retention requirements.

## Completion checklist

- [ ] Period and template confirmed.
- [ ] Report content matches the user's source; no work details were invented.
- [ ] Ambiguous values and weekly hours were checked and reported.
- [ ] Workbook read-back and available integrity checks passed.
- [ ] User reviewed and approved the workbook.
- [ ] Delivery details were shown and explicitly approved before sending.
- [ ] External delivery was verified, if requested.
