Convert a Kraken 2 report, which is an annotated NCBI taxonomy tree into generic artifacts for downstream analyses.

> For the full description of the action's inputs, outputs and parameters run `qiime moshpit kraken2‐to‐features --help` in the terminal.

## Inputs
- `reports` ([`SampleData[Kraken2Reports]`](.)): Per-sample Kraken 2 reports.

## Outputs
- `table` ([`FeatureTable[PresenceAbsence]`](.)): A presence/absence table of selected features. The features are not of even ranks, but will be the most specific rank available.
- `taxonomy` ([`FeatureData[Taxonomy]`](.)): Infra-clade ranks are ignored unless they are strain-level. Missing internal ranks are annotated by their next most specific rank, with the exception of k__Bacteria and k__Archaea which match their domain's name.

## Citation
```
@article{key0,
 author = {Manni, Mosè and Berkeley, Matthew R and Seppey, Mathieu and Simão, Felipe A and Zdobnov, Evgeny M},
 doi = {10.1093/molbev/msab199},
 editor = {Kelley, Joanna},
 issn = {1537-1719},
 journal = {Molecular Biology and Evolution},
 language = {en},
 month = {September},
 number = {10},
 pages = {4647--4654},
 shorttitle = {BUSCO Update},
 title = {BUSCO Update: Novel and Streamlined Workflows along with Broader and Deeper Phylogenetic Coverage for Scoring of Eukaryotic, Prokaryotic, and Viral Genomes},
 url = {https://academic.oup.com/mbe/article/38/10/4647/6329644},
 urldate = {2023-08-09},
 volume = {38},
 year = {2021}
}
```