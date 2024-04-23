TODO: Description.

## Artifact Format
```python
class Kraken2OutputDirectoryFormat(model.DirectoryFormat):
    reports = model.FileCollection(
        r'.+output\.(txt|tsv)$', format=Kraken2OutputFormat
    )

    @reports.set_path_maker
    def reports_path_maker(self, sample_id, mag_id=None):
        prefix = f'{sample_id}/{mag_id}_' if mag_id else f'{sample_id}/'
        return f'{prefix}output.txt'

class Kraken2OutputFormat(model.TextFileFormat):
   ...
```

## Expected Folder Structure
```bash
data
├── <prefix>output.txt
⋮
└── <prefix>output.txt
```

## Where to find `SampleData[Kraken2Outputs]`
### As Input
- [`kraken2-to-mag-features`](https://github.com/bokulich-lab/q2-moshpit/wiki/kraken2%E2%80%90to%E2%80%90mag%E2%80%90features)


### As Output
- [`classify-kraken2`](https://github.com/bokulich-lab/q2-moshpit/wiki/classify%E2%80%90kraken2)
