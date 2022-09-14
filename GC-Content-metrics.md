The **GC Content metrics** facet reports statistics regarding the GC content for records within the file. 

## Overview

Plainly put, a histogram representing 0% to 100% GC content is initialized with a counter per percentage point (all bins start at zero). For every record in the file, the following happens:

* If the record is marked as a duplicate record, a secondary record, or an unmapped record, the `ignored_flags` counter is incremented by one and the record is ignored.
* If the sequence length is too short (< 100 nucleobases), this can bias our GC content distribution. Thus, the `ignored_too_short` counter is incremented and the record is ignored.
* A random selection of 100 nucleobases is taken from the record for evaluation. The GC content of that selection is calculated as a percentage from 0% to 100%, and the respective bin within the histogram is incremented. The `processed` counter is incremented by one.

## Outputs

The report is delivered at `<output_prefix>.gc_content.json` as a JSON file with the following top-level keys.

| Key | Description |
|-----|-------------|
| `histogram` | Contains a histogram representing the number of records that have 0% to 100% GC content. |
| `records` | Contains metrics related to simple record counting for this facet. Includes details on how many records were processed versus how many were ignored and for what reason. |
| `nucleobases` | Contains metrics related to simple nucleobase counting for this facet. |
| `summary` | Contains summary statistics regarding this QC facet, most notably the mean GC content for this file. |

### Histogram

As described above, the histogram spans a range of 0% to 100% GC content for a particular record. The number within each bin represents the number of records that (a) passed our simple checks and (b) had a GC content of that particular percentage.

### Records

The records field contains metrics regarding how many records were processed, how many records were ignored, and the reason for each ignored record.

### Nucleobases

The nucleobases field counts up G/C, A/T, and _other_ nucleobases contained within the file. This is used in the final determination for the mean GC content of the file.

### Summary

Contains summary statistics for the file:

* `gc_content_pct`. Mean GC content for the file.
* `ignored_flags_pct`. Percentage of records that were ignored because of bad flags.
* `ignored_too_short_pct`. Percentage of records that were ignored because the length was too short.