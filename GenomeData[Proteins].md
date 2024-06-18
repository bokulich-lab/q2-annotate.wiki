Collection of protein fasta files in multiple FASTA format.

## Artifact Format
```python
class ProteinsDirectoryFormat(model.DirectoryFormat):
    proteins = model.FileCollection(r'(.*\_)?proteins[0-9]*\.(fa|faa|fasta)$',
                                    format=ProteinFASTAFormat)

    @proteins.set_path_maker
    def proteins_path_maker(self, genome_id):
        return '%s_proteins.fasta' % genome_id
```

## Expected Folder Structure
```shell
data
├── <some_ID_or_folder>proteins<some_number>.fasta
⋮
└── <some_ID_or_folder>proteins<some_number>.fasta
```

## Where to find `GenomeData[Proteins]`
- [Predict genes from MAGs](https://github.com/bokulich-lab/q2-moshpit/wiki/Predict-Genes-from-MAGs) tutorial.
- [Functional Annotation of MAGs (or Contigs)](https://github.com/bokulich-lab/q2-moshpit/wiki/Functional-Annotation-of-MAGs-(or-Contigs)) tutorial.
- Actions in `q2-moshpit` that have this semantic type:

### As Output
- [`qiime moshpit predict-genes-prodigal`](https://github.com/bokulich-lab/q2-moshpit/wiki/predict%E2%80%90genes%E2%80%90prodigal)
- [`fetch‐eggnog‐hmmer‐db`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90eggnog%E2%80%90hmmer%E2%80%90db)


