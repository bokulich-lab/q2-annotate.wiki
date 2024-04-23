Report of a Kraken 2 database.

## Artifact Format
```python
Kraken2DBReportDirectoryFormat = model.SingleFileDirectoryFormat(
    'Kraken2DBReportDirectoryFormat', 'report.txt', Kraken2DBReportFormat
)
```

## Expected Folder Structure
```bash
data
└── report.txt
```

## Where to find `Kraken2DBReport`
### As Output
- [`inspect-kraken2-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/inspect%E2%80%90kraken2%E2%80%90db)