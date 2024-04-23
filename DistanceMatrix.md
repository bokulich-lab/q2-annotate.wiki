A symmetric matrix representing distances between entities.

## Artifact Format
```python
class LSMatFormat(model.TextFileFormat):
    def sniff(self):
        sniffer = skbio.io.io_registry.get_sniffer('lsmat')
        return sniffer(str(self))[0]

DistanceMatrixDirectoryFormat = model.SingleFileDirectoryFormat(
    'DistanceMatrixDirectoryFormat', 'distance-matrix.tsv', LSMatFormat)
```

## Expected Folder Structure
```bash
data
└── distance-matrix.tsv
```

## Where to find `DistanceMatrix`
### As Input
- [`dereplicate‐mags`](https://github.com/bokulich-lab/q2-moshpit/wiki/dereplicate%E2%80%90mags)