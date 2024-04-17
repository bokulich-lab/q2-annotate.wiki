Creates a Diamond database for a specific taxon.
> - For the full description of the action's inputs, outputs and parameters run `qiime moshpit build‐eggnog‐diamond‐db --help` in the terminal.

## Inputs
- `eggnog-proteins` ([`ReferenceDB[EggnogProteinSequences]`](https://github.com/bokulich-lab/q2-moshpit/wiki/ReferenceDB%5BEggnogProteinSequences%5D)): eggNOG protein database (generated through the [`fetch-eggnog-proteins`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90eggnog%E2%80%90proteins) action)

## Parameters
- `taxon` (Integer): Taxon ID number.

## Outputs
- `diamond-db` ([`ReferenceDB[Diamond]`](https://github.com/bokulich-lab/q2-moshpit/wiki/ReferenceDB%5BDiamond%5D)): Diamond reference database.

## Tutorials
List of tutorials that involve this action. 

- [Functional Annotation of MAGs (or Contigs)](https://github.com/bokulich-lab/q2-moshpit/wiki/Functional-Annotation-of-MAGs-(or-Contigs))

## Citation
```
@article{key0,
 author = {Buchfink, Benjamin and Reuter, Klaus and Drost, Hajk-Georg},
 copyright = {2021 The Author(s)},
 doi = {10.1038/s41592-021-01101-x},
 issn = {1548-7105},
 journal = {Nature Methods},
 keywords = {Computational biology and bioinformatics, Genome informatics, Genomic analysis, Sequencing, Software},
 language = {en},
 month = {April},
 note = {Number: 4},
 number = {4},
 pages = {366--368},
 publisher = {Nature Publishing Group},
 title = {Sensitive protein alignments at tree-of-life scale using DIAMOND},
 url = {https://www.nature.com/articles/s41592-021-01101-x},
 urldate = {2023-12-01},
 volume = {18},
 year = {2021}
}

@article{key1,
 author = {Huerta-Cepas, Jaime and Szklarczyk, Damian and Heller, Davide and Hernández-Plaza, Ana and Forslund, Sofia K and Cook, Helen and Mende, Daniel R and Letunic, Ivica and Rattei, Thomas and Jensen, Lars J and von Mering, Christian and Bork, Peer},
 doi = {10.1093/nar/gky1085},
 issn = {0305-1048},
 journal = {Nucleic Acids Research},
 month = {January},
 number = {D1},
 pages = {D309--D314},
 shorttitle = {eggNOG 5.0},
 title = {eggNOG 5.0: a hierarchical, functionally and phylogenetically annotated orthology resource based on 5090 organisms and 2502 viruses},
 url = {https://doi.org/10.1093/nar/gky1085},
 urldate = {2024-01-18},
 volume = {47},
 year = {2019}
}
```