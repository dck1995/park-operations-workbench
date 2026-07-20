---
name: park-operations-workbench
description: Organize and maintain industrial-park operations from local office files. Use for tasks involving enterprise visit spreadsheets, daily and weekly Word reports, park source libraries, project prioritization, source verification, and document-safe writeback.
---

# Park Operations Workflow

Turn verified local office files into traceable operations records, project priorities, and report content. Preserve source files and make every derived conclusion traceable.

## Establish The Source Contract

Before implementing, identify and show the user the chosen sources:

- Enterprise master: one visit-register `.xlsx`; do not substitute report inference when the spreadsheet is designated as authoritative.
- Project evidence: recent weekly-report `.docx` files. Default to the latest four weeks unless the user specifies another window.
- Source library: one folder containing policy, contract, ledger, and park materials.
- Workbench data: a local SQLite database for confirmed items, user edits, history, and exclusions only.

Keep originals in place. Never overwrite an Excel or Word source without a preview, a clear user confirmation where appropriate, and a timestamped backup in the same storage area. Make missing, locked, or malformed files visible as actionable errors.

## Maintain The Working Flow

Use this flow for routine operations work:

1. Read the existing project instructions and source index before making factual claims.
2. Create a read-only index first; retain source path and modification time with every indexed result.
3. Keep confirmed projects, user edits, and audit history separate from original source files. Do not migrate source data merely for convenience.
4. Keep enterprise follow-up based on the designated spreadsheet; filter blank rows and never invent names.
5. Derive project candidates only from the designated report window, then require human confirmation before adding a candidate to the confirmed project board.
6. Update confirmed-project progress when source reports refresh, but respect explicit cancellation/exclusion records.
7. For document writeback, modify only the selected date or the current weekly section; do not rewrite earlier daily entries.

Use the report-writing conventions and priority rubric in [references/operations-rules.md](references/operations-rules.md).

## Validate

Before finishing, verify all applicable items:

- Empty spreadsheet rows do not appear as enterprises.
- Candidate score reasons and total score match the rubric.
- Cancelling a confirmed project keeps it excluded on refresh.
- A report write creates a backup and preserves prior dates.
