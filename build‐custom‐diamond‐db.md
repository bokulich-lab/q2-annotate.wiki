Creates an artifact containing a Diamond database from a protein database.
> - For the full description of the action's inputs, outputs and parameters run `qiime moshpit build‐custom‐diamond‐db --help` in the terminal.

### Inputs
- `seqs` ([`FeatureData[ProteinSequence]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BProteinSequence%5D)): Protein reference database.
- `taxonomy` ([`ReferenceDB[NCBITaxonomy]`](https://github.com/bokulich-lab/q2-moshpit/wiki/ReferenceDB%5BNCBITaxonomy%5D)): Reference taxonomy. This input is optional but it's needed if you want the resulting database to have taxonomy features.

### Outputs
- `diamond-db` ([`ReferenceDB[Diamond]`](https://github.com/bokulich-lab/q2-moshpit/wiki/ReferenceDB%5BDiamond%5D)):  Diamond database.

## Example Use
```bash
qiime moshpit build-custom-diamond-db \
   --i-seqs my_proteins.qza \
   --o-diamond-db diamond.qza \
   --verbose
```

## Tutorials
List of tutorials that involve this action. 

- [Functional Annotation of MAGs (or Contigs)](https://github.com/bokulich-lab/q2-moshpit/wiki/Functional-Annotation-of-MAGs-(or-Contigs))

## Links to Relevant Resources
- [NCBI FTP server](https://ftp.ncbi.nlm.nih.gov/)

## Citation
```
@misc{key0,
 note = {Bethesda (MD): National Library of Medicine (US), National Center for Biotechnology Information;},
 title = {National Center for Biotechnology Information (NCBI)},
 url = {https://www.ncbi.nlm.nih.gov/}
}
```