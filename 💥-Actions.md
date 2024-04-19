## Documentation for `q2-mosphit` Actions

| Action      | Description |
| ----------- | ----------- |
| [`bin-contigs-metabat`](https://github.com/bokulich-lab/q2-moshpit/wiki/bin%E2%80%90contigs%E2%80%90metabat)      | This method uses MetaBAT 2 to bin contigs into MAGs.|
| [`build-custom-diamond-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/build%E2%80%90custom%E2%80%90diamond%E2%80%90db)   | Creates a Diamond database from a custom protein database.|
|[`build-eggnog-diamond-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/build%E2%80%90eggnog%E2%80%90diamond%E2%80%90db)||
|[`classify-kaiju`](https://github.com/bokulich-lab/q2-moshpit/wiki/classify%E2%80%90kaiju) TODO||
|[`dereplicate‐mags`](https://github.com/bokulich-lab/q2-moshpit/wiki/dereplicate%E2%80%90mags) TODO||
|[`eggnog-annotate`](https://github.com/bokulich-lab/q2-moshpit/wiki/eggnog%E2%80%90annotate)||
|[`eggnog-diamond-search`](https://github.com/bokulich-lab/q2-moshpit/wiki/eggnog%E2%80%90diamond%E2%80%90search)||
|[`estimate-bracken`](https://github.com/bokulich-lab/q2-moshpit/wiki/estimate%E2%80%90bracken) TODO||
|[`evaluate‐busco`](https://github.com/bokulich-lab/q2-moshpit/wiki/evaluate%E2%80%90busco)||
|[`predict-genes-prodigal`](https://github.com/bokulich-lab/q2-moshpit/wiki/predict%E2%80%90genes%E2%80%90prodigal)||
|[`fetch‐busco‐db`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90busco%E2%80%90db)||
|[`fetch-diamond-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90diamond%E2%80%90db)||
|[`fetch-eggnog-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90eggnog%E2%80%90db)||
|[`fetch-eggnog-proteins`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90eggnog%E2%80%90proteins)||
|[`fetch-ncbi-taxonomy`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90ncbi%E2%80%90taxonomy)||

### Partition and Collate Actions
#### Partition
Partition-actions take artifacts that contain multiple files (from different fasta files from different samples for example or different fasta files for the same sample) and create several (of the same semantic type) with a subset of the initial files. This action is often useful when looking to run the same action in parallel with smaller chunks of the input. 

| Action      | Description |
| ----------- | ----------- |
|[`partition-orthologs`](https://github.com/bokulich-lab/q2-moshpit/wiki/partition%E2%80%90orthologs) TODO||
|[`partition‐sample‐data‐mags`](https://github.com/bokulich-lab/q2-moshpit/wiki/partition%E2%80%90sample%E2%80%90data%E2%80%90mags) TODO||
|[`partition‐feature‐data‐mags`](https://github.com/bokulich-lab/q2-moshpit/wiki/partition%E2%80%90feature%E2%80%90data%E2%80%90mags) TODO||

#### Collate
The collate-actions do the exact opposite. They take a collection of artifacts of the same semantic type and aggregate them into one artifact. Usually one uses these actions after having partitioned and processed data to collect it again under the same file. 

| Action      | Description |
| ----------- | ----------- |
|[`collate-orthologs`](https://github.com/bokulich-lab/q2-moshpit/wiki/collate%E2%80%90orthologs) TODO||
|[`collate-annotations`](https://github.com/bokulich-lab/q2-moshpit/wiki/collate%E2%80%90annotation) TODO||
|[`collate‐sample‐data‐mags`](https://github.com/bokulich-lab/q2-moshpit/wiki/collate%E2%80%90sample%E2%80%90data%E2%80%90mags) TODO||
|[`collate‐feature‐data‐mags`](https://github.com/bokulich-lab/q2-moshpit/wiki/collate%E2%80%90feature%E2%80%90data%E2%80%90mags) TODO||

## Relevant Actions Outside of `q2-mosphit`
Check out this wiki page to find out how to import and extract data into/from Qiime2 artifacts.

| Action      | Description |
| ----------- | ----------- |
|[`qiime tools import/extract`](https://github.com/bokulich-lab/q2-moshpit/wiki/Importing-and-Exporting-Data-into-Qiime2)||
