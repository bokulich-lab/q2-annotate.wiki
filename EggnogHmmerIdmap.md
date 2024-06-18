List of protein families in a profile HMM database.

## Artifact Format
```python
class EggnogHmmerIdmapDirectoryFmt(model.DirectoryFormat):
    idmap = model.File(r'.*\.hmm\.idmap', format=EggnogHmmerIdmapFileFmt)
```

## Expected Folder Structure
```shell
data
└── <taxon_id>.hmm.idmap
```

## Where to find `EggnogHmmerIdmap`
- The [Functional Annotation of MAGs (or Contigs)](https://github.com/bokulich-lab/q2-moshpit/wiki/Functional-Annotation-of-MAGs-(or-Contigs)) tutorial.

Actions that use `ProfileHMM[PressedProtein]` artifacts:

### As Output
- [`fetch‐eggnog‐hmmer‐db`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90eggnog%E2%80%90hmmer%E2%80%90db)

### As Input
- [`eggnog-hmmer-search`](https://github.com/bokulich-lab/q2-moshpit/wiki/eggnog%E2%80%90hmmer%E2%80%90search)



