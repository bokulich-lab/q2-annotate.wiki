This method uses Kraken 2 to classify provided NGS reads or MAGs into taxonomic groups.

> For the full description of the action's inputs, outputs, and parameters run `qiime moshpit classify‐kraken2 --help` in the terminal.

### Inputs
- `seqs` ([`SampleData[SequencesWithQuality]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BSequencesWithQuality%5D) `|` [`SampleData[PairedEndSequencesWithQuality]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BPairedEndSequencesWithQuality%5D) `|` [`SampleData[Contigs]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BContigs%5D)`|`[`FeatureData[MAG]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BMAG%5D)): Sequences to be classified. Both, single-/paired-end reads and assembled MAGs, can be provided.
- `kraken2_db` ([`Kraken2DB`](https://github.com/bokulich-lab/q2-moshpit/wiki/Kraken2DB)): Kraken 2 database.

### Outputs
- `reports` ([`SampleData[Kraken2Reports]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BKraken2Reports%5D) `|` [`FeatureData[Kraken2Reports]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BKraken2Reports%5D)): Reports produced by Kraken2.
- `hits` ([`SampleData[Kraken2Outputs]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BKraken2Outputs%5D) `|` [`FeatureData[Kraken2Outputs]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BKraken2Outputs%5D)): Output files produced by Kraken2.


## Example Use
```shell
qiime moshpit classify-kraken2 \
   --i-seqs seqs.qza \
   --i-kraken2-db kraken_db.qza \
   --o-hits hits \ # output folder
   --o-reports reports \ # output folder
   --verbose
```

## Citation
```
@article{key0,
 author = {Wood, Derrick E. and Lu, Jennifer and Langmead, Ben},
 doi = {10.1186/s13059-019-1891-0},
 issn = {1474-760X},
 journal = {Genome Biology},
 keywords = {Alignment-free methods, Metagenomics, Metagenomics classification, Microbiome, Minimizers, Probabilistic data structures},
 month = {nov},
 number = {1},
 pages = {257},
 title = {Improved metagenomic analysis with Kraken 2},
 url = {https://doi.org/10.1186/s13059-019-1891-0},
 urldate = {2023-01-17},
 volume = {20},
 year = {2019}
}
```