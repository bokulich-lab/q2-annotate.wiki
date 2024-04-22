Collate multiple `FeatureData[MAG]` artifacts into one.

> For the full description of the action's inputs, outputs, and parameters run `qiime moshpit collate‐feature‐data‐mags --help` in the terminal.

### Inputs
- `mags` ([`List[FeatureData[MAG]]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BMAG%5D)): MAGs to be partitioned. Must be a folder with nothing but `FeatureData[MAG]` artifacts.

### Outputs
- `collated_mags` ([`FeatureData[MAG]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BMAG%5D)): Partitioned MAGs.

## Example Use
```bash
qiime moshpit partition‐feature‐data‐mags \
   --i-mags mags \ # Folder with FeatureData[MAG] artifacts
   --o-collated_mags collated_mags.qza \
   --verbose
```
