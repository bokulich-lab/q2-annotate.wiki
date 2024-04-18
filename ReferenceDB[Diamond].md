Diamond reference database.

## Artifact Format
```python
DiamondDatabaseDirFmt = model.SingleFileDirectoryFormat(
    'DiamondDatabaseDirFmt', 'ref_db.dmnd', DiamondDatabaseFileFmt)
```

## Expected Folder Structure
```bash
data
└── ref_db.dmnd
```

## Where to find `ReferenceDB[Diamond]`
### As Output
- [`build-custom-diamond-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/build%E2%80%90custom%E2%80%90diamond%E2%80%90db)
- [`build-eggnog-diamond-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/build%E2%80%90eggnog%E2%80%90diamond%E2%80%90db)
- [`fetch-diamond-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90diamond%E2%80%90db)

### As Input
- [`eggnog-diamond-search`](https://github.com/bokulich-lab/q2-moshpit/wiki/eggnog%E2%80%90diamond%E2%80%90search)

## Relevant Resources
- [Diamond GitHub](https://github.com/bbuchfink/diamond)