# Overview

The `ngs view` utility prints various next-generation sequencing files formats to the `stdout` stream. This command also effectively acts as a linter, as any files that are not within spec (as defined by [noodles](https://github.com/zaeleus/noodles)) will throw an error.

The following file formats are supported or are scheduled to be supported in the near future.

| File Format | Supported | (Predicted) Version Support Included |
|:------------|:---------:|:------------------------------|
| SAM | ❌ | _Scheduled for 0.4.0_ ([issue](https://github.com/stjude-rust-labs/ngs/issues/14)) |
| BAM | ✅ | _Waiting for 0.4.0_ |
| CRAM | ✅ | _Waiting for 0.4.0_ |
| GFF | ❌ | _Scheduled for 0.5.0_ ([issue](https://github.com/stjude-rust-labs/ngs/issues/12)) |
| GTF | ❌ | _Scheduled for 0.5.0_ ([issue](https://github.com/stjude-rust-labs/ngs/issues/13)) |

## Mode

`ngs view` supports three different viewing modes:

- **`--mode full`.** Prints both the header and the records within the file.
- **`--mode header-only`.** Prints only the header (and not the records) of the file.
- **`--mode records-only`.** Prints only the records (and not the header) within the file.