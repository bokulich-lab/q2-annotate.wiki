Takes a collection of `FeatureData[NOG]`s and collates them into a single artifact.

> For the full description of the action's inputs, outputs, and parameters run `qiime moshpit collate‐annotations --help` in the terminal.

### Inputs
- `ortholog_annotations` ([`List[FeatureData[NOG]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BNOG%5D)): Collection of ortholog annotations. Must be a folder with nothing but `FeatureData[NOG]` artifacts.

### Outputs
- `collated_annotations` ([`FeatureData[NOG]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BNOG%5D)): Collated ortholog annotations.

## Example Use
```bash
qiime moshpit collate‐annotations \
   --i-mags annotations \ # folder with FeatureData[NOG] artifacts
   --o-partitioned_mags collated_annotations.qza \
   --verbose
```
