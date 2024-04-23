Convert a Kraken 2 report, which is an annotated NCBI taxonomy tree into generic artifacts for downstream analyses.

> For the full description of the action's inputs, outputs and parameters run `qiime moshpit kraken2‐to‐mag‐features --help` in the terminal.

## Inputs
- `reports` ([`FeatureData[Kraken2Report % Properties('mags')]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BKraken2Reports%5D)): Per-sample Kraken 2 reports.
- `hits` ([`FeatureData[Kraken2Output % Properties('mags')]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BKraken2Outputs%5D)): Per-sample Kraken 2 output files.

## Outputs
- `taxonomy` ([`FeatureData[Taxonomy]`](.)): Infra-clade ranks are ignored unless they are strain-level. Missing internal ranks are annotated by their next most specific rank, with the exception of k__Bacteria and k__Archaea which match their domain's name.