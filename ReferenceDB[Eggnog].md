eggNOG annotation database.

## Artifact Format
```python
class EggnogRefDirFmt(model.DirectoryFormat):
    eggnog = model.FileCollection(r'eggnog.*db.*',
                                  format=EggnogRefBinFileFmt)

    @eggnog.set_path_maker
    def eggnog_path_maker(self, name):
        return str(name)
```

## Expected Folder Structure
```bash
data
├── eggnog.db
├── eggnog.taxa.db
├── eggnog.taxa.tar.gz
├── eggnog.taxa.db.traverse.pkl
└── eggnog_proteins.dmnd.gz
```

## Where to find `ReferenceDB[Eggnog]`
### As Output
- [`fetch-eggnog-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90eggnog%E2%80%90db)

### As Input
- [`eggnog-annotate`](https://github.com/bokulich-lab/q2-moshpit/wiki/eggnog%E2%80%90annotate)

## Relevant Resources
- [eggNOG web page](http://eggnog-mapper.embl.de/)