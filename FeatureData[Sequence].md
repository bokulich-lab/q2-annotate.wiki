Unaligned DNA sequences associated with a set of feature identifiers (e.g., ASV sequences or OTU representative sequence). Exactly one sequence is associated with each feature identfiier.

## Artifact Format
```python
DNASequencesDirectoryFormat = model.SingleFileDirectoryFormat(
    'DNASequencesDirectoryFormat', 'dna-sequences.fasta', DNAFASTAFormat))
```

## Expected Folder Structure
```bash
data
└── dna-sequences.fasta
```

## Where to find `FeatureData[Sequence]`
### As Input
- [`build-kraken-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/build%E2%80%90kraken%E2%80%90db)