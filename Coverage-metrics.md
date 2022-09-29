The **Coverage Metrics** facet reports statistics related to coverage. Statistics are generally reported on a per-sequence basis for the supported sequences. The report is delivered at under the `coverage` key within the `results.json` file. You can easily examine the output of the general facet by using `jq`:

```bash
cat results.json | jq .coverage
```

## Outputs

This facet has the following top-level keys,

| Key       | Description |
|-----------|-------------|
| `mean_coverage` | Mean coverage for a given supported sequence (as specified by the key). |
| `median_coverage` | Median coverage for a given supported sequence (as specified by the key). |
| `median_over_mean_coverage` | Median coverage divided by mean coverage for a given supported sequence (as specified by the key). |
| `ignored` | Statistics on how many positions were ignored (usually because they had too high coverage for our histogram to support). |
| `histograms` | One histogram per supported sequence that shows the distribution of coverage across positions on that sequence. |
