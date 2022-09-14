`ngs derive` is the predecessor to the [`ngsderive`](https://github.com/stjudecloud/ngsderive) command line tool. The goal of this subcommand is to provide a forensic analysis tool useful in backwards computing information from next-generation sequencing data. The following forensic analysis tools are supported or will be supported in the future:

| Forensic Analysis Tool   | Description | Supported |
|--------------------------|-------------|-----------|
| `ngs derive instrument ` | Infer which Illumina instrument was used to generate the data by matching against known instrument and flowcell naming patterns. Each guess comes with a confidence score. | ✅ Yes |
| `ngs derive strandedness` | Infer from the data whether RNA-Seq data was generated using a Stranded-Forward, Stranded-Reverse, or Unstranded protocol. | ❌ Not yet |
| `ngs derive readlen` | Compute the distribution of read lengths in the file and attempt to guess what the original read length of the experiment was. | ❌ Not yet |
| `ngs derive encoding` | Infers which encoding scheme was used to store PHRED scores as ASCII characters. | ❌ Not yet |