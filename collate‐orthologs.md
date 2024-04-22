Takes a collection of `FeatureData[NOG]`s and collates them into a single artifact.

> For the full description of the action's inputs, outputs, and parameters run `qiime moshpit collate‐orthologs --help` in the terminal.

### Inputs
- `ortholog_annotations` ([`List[FeatureData[NOG]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BNOG%5D)): Collection of ortholog annotations.

### Parameters
- `num_partitions` (Int): Number of partitions to create.

### Outputs
- `collated_annotations` ([`FeatureData[NOG]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BNOG%5D)): Collated ortholog annotations.

## Example Use
```bash
qiime moshpit collate‐orthologs \
   --i-mags annotations.qza \
   --p-num_partitions 2
   --o-partitioned_mags collated_annotations.qza \
   --verbose
```
