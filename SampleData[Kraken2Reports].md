TODO: Description.

## Artifact Format
```python
class Kraken2ReportDirectoryFormat(model.DirectoryFormat):
    reports = model.FileCollection(
        r'.+report\.(txt|tsv)$', format=Kraken2ReportFormat
    )

    @reports.set_path_maker
    def reports_path_maker(self, sample_id, mag_id=None):
        prefix = f'{sample_id}/{mag_id}_' if mag_id else f'{sample_id}/'
        return f'{prefix}report.txt'
```

## Expected Folder Structure
```bash
data
├── <prefix>report.<txt|tsv>
⋮
└── <prefix>report.<txt|tsv>
```

## Where to find `SampleData[Kraken2Reports]`
### As Input
- [`kraken2-to-mag-features`](https://github.com/bokulich-lab/q2-moshpit/wiki/kraken2%E2%80%90to%E2%80%90mag%E2%80%90features)
- [`kraken2-to-features`](https://github.com/bokulich-lab/q2-moshpit/wiki/kraken2%E2%80%90to%E2%80%90features)

### As Output
- [`classify-kraken2`](https://github.com/bokulich-lab/q2-moshpit/wiki/classify%E2%80%90kraken2)
- [`estimate-bracken`](https://github.com/bokulich-lab/q2-moshpit/wiki/estimate%E2%80%90bracken)