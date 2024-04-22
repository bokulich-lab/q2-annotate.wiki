This method uses Kraken 2 to classify provided NGS reads or MAGs into taxonomic groups.

> For the full description of the action's inputs, outputs, and parameters run `qiime moshpit classify‐kaiju --help` in the terminal.

### Inputs
- `seqs` ([`SampleData[SequencesWithQuality]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BSequencesWithQuality%5D) `|` [`SampleData[PairedEndSequencesWithQuality]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BPairedEndSequencesWithQuality%5D)): Sequences to be classified.
- `db` ([`KaijuDB`](https://github.com/bokulich-lab/q2-moshpit/wiki/KaijuDB)): Kaiju database.

### Outputs
- `abundances` ([`FeatureTable[Frequency]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureTable%5BFrequency%5D)): Read abundances.
- `taxonomy` ([`FeatureData[Taxonomy]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BTaxonomy%5D)): Linked taxonomy.

## Example Use
```bash
qiime moshpit classify-kaiju \
   --i-db kaiju_db.qza \
   --i-seqs seqs.qza \
   --o-abundances abundancs.qza \
   --o-taxonomy taxnomy.qza \
   --verbose 
```

## Citation
```
@article{key0,
 author = {Menzel, Peter and Ng, Kim Lee and Krogh, Anders},
 doi = {10.1038/ncomms11257},
 issn = {2041-1723},
 journal = {Nature Communications},
 keywords = {Classification and taxonomy,Metagenomics},
 month = {April},
 number = {1},
 pages = {11257},
 publisher = {Nature Publishing Group},
 title = {Fast and Sensitive Taxonomic Classification for Metagenomics with Kaiju},
 volume = {7},
 year = {2016}
}
```