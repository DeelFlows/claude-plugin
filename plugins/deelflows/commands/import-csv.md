---
description: Import a CSV, TSV or JSON file into DeelFlows as Contacts or Catalog products, with a full preview of every row before anything is saved and a per-row error report after.
argument-hint: "<path to .csv | .tsv | .json> [contacts|products] [catalog name]"
---

Use the **deelflows-catalog-csv-import** skill to import: $ARGUMENTS

1. No path given? List the `.csv`, `.tsv` and `.json` files here and ask which one to import. Read it, then show the headers, row count and 3 masked sample rows.
2. Decide on Contacts or Catalog products, and ask if it's unclear.
3. **Contacts**
   - Map the headers with `workspace_get`. Propose any missing user properties, with types and with options taken from the file's distinct values.
   - Ask for the default country only if some phones lack one, and ask where consent came from (`consent.source`).
   - Preview with `subscriber_import_csv` (no `confirmation_id`). Group the invalid rows by reason and offer fixes.
   - After a yes, run the same call again with `confirmation_id`. Follow a queued job with `subscriber_import_status`.
   - Explain that the imported Contacts are Not opted in, and how they can opt in.
4. **Products**
   - Run `catalog_list`, plus `catalog_create` / `catalog_update_schema` if needed (send every field).
   - Pick a stable `external_key` per row and convert values to the field types.
   - Show the first 5 converted rows, then call `product_bulk_import` in chunks of 200.
5. Report the created / updated / skipped / failed counts and the failed rows with their reasons, then verify with `subscriber_search { "tag" }` or `product_list`.

Before any tool call that sends, submits, publishes, imports, deletes, changes webhooks, or changes a live AI Agent, show what will happen and wait for the user's explicit yes.
