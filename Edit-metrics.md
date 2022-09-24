The **Edit Metrics** facet reports statistics regarding edits to the reference sequence for read ones and read twos. The report is delivered at under the `edits` key within the `results.json` file. You can easily examine the output of the general facet by using `jq`:

```bash
cat results.json | jq .edits
```