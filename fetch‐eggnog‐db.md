Download the Eggnog database for functional annotation. 
> - At least 80 GB of storage space is required to run this action.
> - For the full description of the action's inputs, outputs and parameters run `qiime moshpit fetch‐eggnog‐db --help` in the terminal.

### Inputs
No inputs are required.

### Outputs
- `eggnog-db` ([`ReferenceDB[Eggnog]`](https://github.com/bokulich-lab/q2-moshpit/wiki/ReferenceDB%5BEggnog%5D)): Eggnog database.

## Example Use
```bash
qiime moshpit fetch-eggnog-db \
   --o-eggnog-db eggnog.db \
   --verbose
```

## Tutorials
List of tutorials that involve this action. 

- [Functional Annotation of MAGs (or Contigs)](https://github.com/bokulich-lab/q2-moshpit/wiki/Functional-Annotation-of-MAGs-(or-Contigs))

## Links to Relevant Resources
- [EggNOG webpage](http://eggnog5.embl.de/#/app/home)

## Citation
```
@article{key0,
@article{key0,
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