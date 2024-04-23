Bracken database.

## Artifact Format
```python
class BrackenDBDirectoryFormat(model.DirectoryFormat):
    kmers = model.FileCollection(
        r'database(\d{2,})mers\.kmer_distrib$', format=BrackenDBFormat
    )

    @kmers.set_path_maker
    def kmers_path_maker(self, read_len):
        return f'database{read_len}mers.kmer_distrib'
```

## Expected Folder Structure
```bash
data
├── database<read_lenght>mers.kmer_distrib
⋮
└── database<read_lenght>mers.kmer_distrib
```

## Where to find `BrackenDB`
### As Output
- [`build-kraken-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/build%E2%80%90kraken%E2%80%90db)

### As Input
- [`estimate-bracken`](https://github.com/bokulich-lab/q2-moshpit/wiki/estimate%E2%80%90bracken)