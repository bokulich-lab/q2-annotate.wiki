Collate a collection of `SampleData[MAGs]` artifacts into a single one.

> For the full description of the action's inputs, outputs, and parameters run `qiime moshpit collate‐sample‐data‐mags --help` in the terminal.

### Inputs
- `mags` ([`List[SampleData[MAGs]]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BMAGs%5D)): Collection of MAGs. They all must be contained in a folder with nothing but `SampleData[MAGs]` artifacts.

### Outputs
- `partitioned_mags` ([`SampleData[MAGs]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BMAGs%5D)): Collated MAGs.

## Example Use
```bash
qiime moshpit collate‐sample‐data‐mags \
   --i-mags mags \ # Folder with SampleData[MAGs] artifacts inside
   --o-collated_mags collated_mags.qza \
   --verbose
```
