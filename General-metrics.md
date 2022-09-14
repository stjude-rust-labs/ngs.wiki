The **General Metrics** facet reports general statistics about the records contained within the file. The report is delivered at `<output_prefix>.summary.json` as a JSON file with the following top-level keys.

| Key | Description |
|-----|-------------|
| `record_metrics` | Metrics regarding record counts, including total number of records, unmapped records, duplicate records, and the designation of records (primary, secondary, supplementary). |
| `summary` | Contains summary metrics for this facet, including duplication record percentage and unmapped record percentage. |