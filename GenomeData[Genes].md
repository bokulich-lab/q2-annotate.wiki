Collection of gene feature tables (Generic Feature Format Version 3 a.k.a GFF3) describing, among other things, gene-loci.

## Artifact Format
```python
class GenesDirectoryFormat(model.DirectoryFormat):
    genes = model.FileCollection(r'(.*\_)?genes[0-9]*\.(fa|fna|fasta)$',
                                 format=DNAFASTAFormat)

    @genes.set_path_maker
    def genes_path_maker(self, genome_id):
        return '%s_genes.fasta' % genome_id
```

## Expected Folder Structure
```shell
data
├── <some_ID_or_folder>genes<some_number>.fasta
⋮
└── <some_ID_or_folder>genes<some_number>.fasta
```

## Where to find `GenomeData[Genes]`
- [Predict genes from MAGs](https://github.com/bokulich-lab/q2-moshpit/wiki/Predict-Genes-from-MAGs) tutorial.
- Actions in `q2-moshpit` that have this semantic type:

### As Output
- [`predict-genes-prodigal`](https://github.com/bokulich-lab/q2-moshpit/wiki/predict%E2%80%90genes%E2%80%90prodigal)

