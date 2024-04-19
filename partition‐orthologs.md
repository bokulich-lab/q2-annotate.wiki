Partition a `SampleData[BLAST6]` artifact into smaller `SampleData[BLAST6]` artifacts containing subsets of the BLAST6 reports.

> For the full description of the action's inputs, outputs, and parameters run `qiime moshpit partition‐orthologs --help` in the terminal.

### Inputs
- `orthologs` ([`SampleData[BLAST6]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BBLAST6%5D)): BLAST6 reports to be partitioned.

### Parameters
- `num_partitions` (Int): Number of partitions to create.

### Outputs
- `partitioned_orthologs` ([`Collection[SampleData[BLAST6]]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BBLAST6%5D)): Partitioned BLAST6 reports.

## Example Use
```bash
qiime moshpit partition‐orthologs \
   --i-mags orthologs.qza \
   --p-num_partitions 2
   --o-partitioned_orthologs partitioned_orthologs.qza \
   --verbose
```
