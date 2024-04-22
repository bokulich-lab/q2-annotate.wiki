Partition a `FeatureData[MAG]` artifact into smaller `FeatureData[MAG]` artifacts containing subsets of the MAGs.

> For the full description of the action's inputs, outputs, and parameters run `qiime moshpit partition‐feature‐data‐mags --help` in the terminal.

### Inputs
- `mags` ([`FeatureData[MAG]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BMAG%5D)): MAGs to be partitioned.

### Parameters
- `num_partitions` (Int): Number of partitions to create.

### Outputs
- `partitioned_mags` ([`Collection[FeatureData[MAG]]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BMAG%5D)): Partitioned MAGs.

## Example Use
```bash
qiime moshpit partition‐feature‐data‐mags \
   --i-mags mags.qza \
   --p-num_partitions 2
   --o-partitioned_mags partitioned_mags.qza \
   --verbose
```
