Alignment results in BLAST6 format (one BLAST6 table per aligned fasta file).

## Artifact Format
```python
class SeedOrthologDirFmt(model.DirectoryFormat):
    seed_orthologs = model.FileCollection(r'.*\..*\.seed_orthologs',
                                          format=OrthologFileFmt,
                                          optional=False)

    @seed_orthologs.set_path_maker
    def seed_ortholog_pathmaker(self, sample_name):
        return str(sample_name.split(sep=".")[0] + ".seed_orthologs")
```

## Expected Folder Structure
```bash
data
├── <optional_folder>/<some_ID>.<prefix>.seed_orthologs
⋮
└── <optional_folder>/<some_ID>.<prefix>.seed_orthologs
```

## Where to find `SampleData[BLAST6]`
### As Output
- [`qiime moshpit eggnog-diamond-search`](https://github.com/bokulich-lab/q2-moshpit/wiki/eggnog%E2%80%90diamond%E2%80%90search)

### As Input
- [`qiime moshpit eggnog-annotate`](https://github.com/bokulich-lab/q2-moshpit/wiki/eggnog%E2%80%90annotate)

### As Input and Output
- [`qiime moshpit partition-orthologs`](https://github.com/bokulich-lab/q2-moshpit/wiki/partition%E2%80%90orthologs)
- [`qiime moshpit collate-orthologs`](https://github.com/bokulich-lab/q2-moshpit/wiki/collate%E2%80%90orthologs)

## Relevant Resources
- [BLAST Command Line Applications User Manual](https://www.ncbi.nlm.nih.gov/books/NBK279684/)