A feature table (e.g., samples by ASVs) where each value in the matrix is a whole number greater than or equal to 0 representing the frequency or count of a feature in the corresponding sample. These data should be raw (not normalized) counts. Said table is stored in `biom` format. Look at the resource below for more information. 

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

## Where to find `FeatureTable[Frequency]`
### As Output
- [`eggnog-diamond-search`](https://github.com/bokulich-lab/q2-moshpit/wiki/eggnog%E2%80%90diamond%E2%80%90search)
- [`estimate-bracken`](https://github.com/bokulich-lab/q2-moshpit/wiki/estimate%E2%80%90bracken)
- [`classify-kaiju`](https://github.com/bokulich-lab/q2-moshpit/wiki/classify%E2%80%90kaiju)

## Relevant Resources
- [The Biological Observation Matrix (BIOM) format](https://biom-format.org/index.html)