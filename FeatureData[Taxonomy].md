Hierarchical metadata or annotations associated with a set of features. This can contain one or more hierarchical levels, and annotations can be anything (e.g., taxonomy of organisms, functional categorization of gene families, ...) as long as it is strictly hierarchical.

## Artifact Format
```python
TSVTaxonomyDirectoryFormat = model.SingleFileDirectoryFormat(
    'TSVTaxonomyDirectoryFormat', 'taxonomy.tsv', TSVTaxonomyFormat)
```

## Expected Folder Structure
```bash
data
└── taxonomy.tsv
```

## Where to find `FeatureData[Taxonomy]`
### As Output
- [`classify-kaiju`](https://github.com/bokulich-lab/q2-moshpit/wiki/classify%E2%80%90kaiju)
- [`kraken2-to-mag-features`](https://github.com/bokulich-lab/q2-moshpit/wiki/kraken2%E2%80%90to%E2%80%90mag%E2%80%90features)
- [`kraken2-to-features`](https://github.com/bokulich-lab/q2-moshpit/wiki/kraken2%E2%80%90to%E2%80%90features)
- [`estimate-bracken`](https://github.com/bokulich-lab/q2-moshpit/wiki/estimate%E2%80%90bracken)