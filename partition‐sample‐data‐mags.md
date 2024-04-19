Partition a `SampleData[MAGs]` artifact into smaller `SampleData[MAGs]` artifacts containing subsets of the MAGs reports.

> For the full description of the action's inputs, outputs, and parameters run `qiime moshpit partition‐sample‐data‐mags --help` in the terminal.

### Inputs
- `mags` ([`SampleData[MAGs]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BMAGs%5D)): MAGs to be partitioned.

### Parameters
- `num_partitions` (Int): Number of partitions to create.

### Outputs
- `partitioned_mags` ([`Collection[SampleData[MAGs]]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BMAGs%5D)): Partitioned MAGs.

## Example Use
```bash
qiime moshpit partition‐sample‐data‐mags \
   --i-mags mags.qza \
   --p-num_partitions 2
   --o-partitioned_mags partitioned_mags.qza \
   --verbose
```
