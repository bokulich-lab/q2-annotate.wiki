Kraken 2 database.

## Artifact Format
```python
class Kraken2DBDirectoryFormat(model.DirectoryFormat):
    hash = model.File(r'hash.k2d', format=Kraken2DBFormat)
    opts = model.File(r'opts.k2d', format=Kraken2DBFormat)
    taxo = model.File(r'taxo.k2d', format=Kraken2DBFormat)
```

## Expected Folder Structure
```bash
data
├── hash.k2d
├── opts.k2d
└── taxo.k2d
```

## Where to find `Kraken2DB`
### As Output
- [`build-kraken-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/build%E2%80%90kraken%E2%80%90db)

### As Input
- [`estimate-bracken`](https://github.com/bokulich-lab/q2-moshpit/wiki/estimate%E2%80%90bracken)
- [`classify-kraken2`](https://github.com/bokulich-lab/q2-moshpit/wiki/classify%E2%80%90kraken2)
- [`inspect-kraken2-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/inspect%E2%80%90kraken2%E2%80%90db)