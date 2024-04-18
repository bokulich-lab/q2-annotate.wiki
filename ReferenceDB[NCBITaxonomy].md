NCBI reference taxonomy.

## Artifact Format
```python
class NCBITaxonomyDirFmt(model.DirectoryFormat):
    node = model.File('nodes.dmp', format=NCBITaxonomyNodesFormat)
    names = model.File('names.dmp', format=NCBITaxonomyNamesFormat)
    tax_map = model.File(
        'prot.accession2taxid.gz',
        format=NCBITaxonomyBinaryFileFmt
    )
```

## Expected Folder Structure
```bash
data
├── nodes.dmp
├── names.dmp
└── prot.accession2taxid.gz
```

## Where to find `ReferenceDB[NCBITaxonomy]]`
### As Output
- [`fetch-ncbi-taxonomy`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90ncbi%E2%80%90taxonomy)

### As Input
- [`build-custom-diamond-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/build%E2%80%90custom%E2%80%90diamond%E2%80%90db)

## Relevant Resources
- [NCBI FTP server](https://ftp.ncbi.nlm.nih.gov/)