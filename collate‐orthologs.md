Takes a collection of `SampleData[BLAST6]`s and collates them into a single artifact.

> For the full description of the action's inputs, outputs, and parameters run `qiime moshpit collate‐orthologs --help` in the terminal.

### Inputs
- `orthologs` ([`List[SampleData[BLAST6]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BBLAST6%5D)): Orthologs to collate. Must be a folder containing nothing but `SampleData[BLAST6]` artifacts. 

### Outputs
- `collated_orthologs` ([`SampleData[BLAST6]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BBLAST6%5D)): Collated orthologs.

## Example Use
```bash
qiime moshpit collate‐orthologs \
   --i-orthologs orthologs \ # Folder with SampleData[BLAST6] artifacts.
   --o-collated_orthologs collated_orthologs.qza \
   --verbose
```
