# The app maps files before they reach bronze

The app applies the mapping itself and sends Databricks one CSV with the standard columns. Excel, encodings, separators, decimal commas and date formats are then handled once, in code that can be tested without Databricks and that the app needs anyway for its preview. Values the app cannot parse are sent unchanged, so Databricks still rejects them and gives the reason. Business rules and duplicates stay on Databricks.

Decided in [#62](https://github.com/LorexGitHub/StoreAtlas/issues/62).

## Considered options

- **Raw columns in bronze, mapped between bronze and silver.** Bronze would hold the file as uploaded, but Databricks would need to handle every file format and every mapping, and the app would parse the same files a second time for its preview.

## Consequences

- Bronze holds the mapped copy. A wrong mapping is fixed by reprocessing from the original, which is deleted 30 days after import; after that the file is uploaded again.
- The copy stays in the volume, so bronze can be rebuilt after the original is gone.
- The copy keeps every row of the original, with the import ID, the row number and, for Excel, the sheet name. Ignored columns are removed.
- Undoing an import marks it as withdrawn. Nothing is deleted from bronze; silver leaves withdrawn imports out.
