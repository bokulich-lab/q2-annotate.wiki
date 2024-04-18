Protein database consisting of a single FASTA file.

## Artifact Format
```python
ProteinSequencesDirectoryFormat = model.SingleFileDirectoryFormat(
    'ProteinSequencesDirectoryFormat',
    'protein-sequences.fasta',
    ProteinFASTAFormat)
```

## Expected Folder Structure
```bash
data
└── protein-sequences.fasta
```

## Where to find `FeatureData[ProteinSequence]`
### As Output
- It must be imported via [`qiime tools import`](https://github.com/bokulich-lab/q2-moshpit/wiki/Importing-and-Exporting-Data-into-Qiime2#import)

### As Input
- [`build-custom-diamond-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/build%E2%80%90custom%E2%80%90diamond%E2%80%90db)