A feature table (e.g., samples by ASVs) where each value indicates is a boolean indication of whether the feature is observed in the sample or not.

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
- [`dereplicate‐mags`](https://github.com/bokulich-lab/q2-moshpit/wiki/dereplicate%E2%80%90mags)
- [`kraken2-to-features`](https://github.com/bokulich-lab/q2-moshpit/wiki/kraken2%E2%80%90to%E2%80%90features)