# Overview

The `ngs convert` subcommand converts between various next-generation sequencing files formats.

Conversions between the following file formats are supported or are scheduled to be supported in the near future.

## SAM/BAM/CRAM conversions

| From | To | Supported | (_Predicted_) Version Support Included |
|:-----|:---|:---------:|:-------------------------------------|
| SAM | BAM | ✅ | _Waiting for 0.4.0_ |
| BAM | SAM | ✅ | _Waiting for 0.4.0_ |
| SAM | CRAM | ❌ | _Waiting on `cram::AsyncWriter` from noodles ([tracking issue](https://github.com/zaeleus/noodles/issues/123))_ |
| CRAM | SAM | ✅ | _Waiting for 0.4.0_ |
| BAM | CRAM | ❌ | _Waiting on `cram::AsyncWriter` from noodles ([tracking issue](https://github.com/zaeleus/noodles/issues/123))_ |
| CRAM | BAM | ✅ | _Waiting for 0.4.0_ |

## GFF/GTF conversions

| From | To | Supported | (Predicted) Version Support Included |
|:-----|:---|:---------:|:-------------------------------------|
| GFF | Block-gzipped GFF | ✅ | _Waiting on 0.4.0_ |