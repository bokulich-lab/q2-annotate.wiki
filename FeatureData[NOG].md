Functional annotation of one or more sets of contigs or MAGs.

## Artifact Format
```python
class OrthologAnnotationDirFmt(model.DirectoryFormat):
    pathspec = r'.+\.annotations'
    annotations = model.FileCollection(pathspec, format=OrthologFileFmt)

    @annotations.set_path_maker
    def annotations_path_maker(self, file_name):
        return file_name.split(sep="_")[0]
```

## Expected Folder Structure
```bash
data
├── <ID>.annotations
⋮
└── <ID>.annotations
```

## Where to find `FeatureData[NOG]`
### As Output
- [`eggnog-annotate`](https://github.com/bokulich-lab/q2-moshpit/wiki/eggnog%E2%80%90annotate)

### As Input and Output
- [`collate-annotations`](https://github.com/bokulich-lab/q2-moshpit/wiki/collate%E2%80%90annotation)

## Relevant Resources
- [eggNOG webpage](http://eggnog-mapper.embl.de/)