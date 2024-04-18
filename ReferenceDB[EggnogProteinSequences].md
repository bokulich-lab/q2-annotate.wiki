eggNOG annotation database.

## Artifact Format
```python
class EggnogProteinSequencesDirFmt(model.DirectoryFormat):
    taxid_info = model.File("e5.taxid_info.tsv", format=EggnogRefTextFileFmt)
    proteins = model.File(
        "e5.proteomes.faa", format=MixedCaseProteinFASTAFormat
    )
```

## Expected Folder Structure
```bash
data
├── e5.taxid_info.tsv
└── e5.proteomes.faa
```

## Where to find `ReferenceDB[EggnogProteinSequences]`
### As Output
- [`fetch-eggnog-proteins`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90eggnog%E2%80%90proteins)

### As Input
- [`build-eggnog-diamond-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/build%E2%80%90eggnog%E2%80%90diamond%E2%80%90db)

## Relevant Resources
- [eggNOG web page](http://eggnog-mapper.embl.de/)