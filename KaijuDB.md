Kaiju database.

## Artifact Format
```python
BIOMV210DirFmt = model.SingleFileDirectoryFormat('BIOMV210DirFmt',
                                                 'feature-table.biom',
                                                 BIOMV210Format)
```

## Expected Folder Structure
```bash
data
└── feature-table.biom
```

## Where to find `FeatureTable[PresenceAbsence]`
### As Output
- [`fetch‐kaiju‐db`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90kaiju%E2%80%90db)

### As Input
- [`classify-kaiju`](https://github.com/bokulich-lab/q2-moshpit/wiki/classify%E2%80%90kaiju)