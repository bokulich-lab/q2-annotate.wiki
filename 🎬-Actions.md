## Documentation for `q2-mosphit` Actions
Qiime2 actions are programs that fetch, transform, or analyze data. Keep in mind that normal data files cannot be used as input to actions. Data must be in the form of artifacts. Read more about artifacts and semantic types in the [Semantic Types page](https://github.com/bokulich-lab/q2-moshpit/wiki/%F0%9F%94%A0-Semantic-Types) or in the [Qimme2 documentation](https://docs.qiime2.org/2024.2/glossary/#:~:text=artifact,with%20other%20software).

Below we list the actions available in `q2-mosphit`. Each action has its dedicated wiki page where you will find input and output descriptions, example use, and citations. Some also contain links to relevant resources. 

### Analysis Actions
The following actions perform some kind of analysis on the input data.

| Action | Description |
| ----------- | ----------- |
| [`bin-contigs-metabat`](https://github.com/bokulich-lab/q2-moshpit/wiki/bin%E2%80%90contigs%E2%80%90metabat)| This method uses MetaBAT 2 to bin contigs into MAGs.|
|[`classify-kaiju`](https://github.com/bokulich-lab/q2-moshpit/wiki/classify%E2%80%90kaiju)|Classify reads using Kaiju.|
|[`classify-kraken2`](https://github.com/bokulich-lab/q2-moshpit/wiki/classify%E2%80%90kraken2)|Perform taxonomic classification of reads or MAGs using Kraken 2.|
|[`dereplicate‐mags`](https://github.com/bokulich-lab/q2-moshpit/wiki/dereplicate%E2%80%90mags)|Dereplicate MAGs from multiple samples.|
|[`eggnog-annotate`](https://github.com/bokulich-lab/q2-moshpit/wiki/eggnog%E2%80%90annotate)|Annotate hits using the eggNOG annotation database.|
|[`eggnog-diamond-search`](https://github.com/bokulich-lab/q2-moshpit/wiki/eggnog%E2%80%90diamond%E2%80%90search)|Find homolog sequences in contigs or MAGs against a Diamond database.|
|[`eggnog-hmmer-search`](https://github.com/bokulich-lab/q2-moshpit/wiki/eggnog%E2%80%90hmmer%E2%80%90search)|Find homolog sequences in contigs or MAGs against a HMMER database. **TODO**| 
|[`estimate-bracken`](https://github.com/bokulich-lab/q2-moshpit/wiki/estimate%E2%80%90bracken)|Perform read abundance re-estimation using Bracken.|
|[`evaluate‐busco`](https://github.com/bokulich-lab/q2-moshpit/wiki/evaluate%E2%80%90busco)|Use BUSCO to assess the quality of assembled MAGs.|
|[`kraken2-to-features`](https://github.com/bokulich-lab/q2-moshpit/wiki/kraken2%E2%80%90to%E2%80%90features)|Select downstream features from Kraken 2.|
|[`kraken2-to-mag-features`](https://github.com/bokulich-lab/q2-moshpit/wiki/kraken2%E2%80%90to%E2%80%90mag%E2%80%90features)|Select downstream MAG features from Kraken 2.|
|[`predict-genes-prodigal`](https://github.com/bokulich-lab/q2-moshpit/wiki/predict%E2%80%90genes%E2%80%90prodigal)|This action uses Prodigal for gene prediction.|
|[`inspect-kraken2-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/inspect%E2%80%90kraken2%E2%80%90db)|Inspect a Kraken 2 database.|

### Build or Fetch Database Actions
These actions fetch or build databases that will be used as input in other actions. 

| Action | Description |
| ----------- | ----------- |
| [`build-custom-diamond-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/build%E2%80%90custom%E2%80%90diamond%E2%80%90db)   | Creates a Diamond database from a custom protein database.|
|[`build-eggnog-diamond-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/build%E2%80%90eggnog%E2%80%90diamond%E2%80%90db)|Creates a Diamond database for a specific taxon.|
|[`build-kraken-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/build%E2%80%90kraken%E2%80%90db)|Build Kraken 2 database.|
|[`fetch‐busco‐db`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90busco%E2%80%90db)|Downloads BUSCO database for the specified lineage.|
|[`fetch-diamond-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90diamond%E2%80%90db)|Downloads the full diamond reference database.|
|[`fetch-eggnog-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90eggnog%E2%80%90db)|Download the eggNOG annotation database.|
|[`fetch-eggnog-proteins`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90eggnog%E2%80%90proteins)|Downloads eggNOG protein database.|
|[`fetch-eggnog-hmmer-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90eggnog%E2%80%90hmmer%E2%80%90db)|Downloads the profile HMMs and other files for a given taxon.|
|[`fetch-kaiju-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90kaiju%E2%80%90db)|Download Kaiju database.|
|[`fetch-ncbi-taxonomy`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90ncbi%E2%80%90taxonomy)|Downloads NCBI reference taxonomy.|

### Partition and Collate Actions
#### Partition
Partition-actions take artifacts that contain multiple files (e.g. different fasta files from different samples or different fasta files for the same sample) and create several artifacts with a subset of the initial files (e.g. one fasta file per artifact). This action is often useful when looking to run the same action in parallel with smaller chunks of the input. 

| Action      | Description |
| ----------- | ----------- |
|[`partition-orthologs`](https://github.com/bokulich-lab/q2-moshpit/wiki/partition%E2%80%90orthologs)|Partition a [`SampleData[BLAST6]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BBLAST6%5D) artifact.|
|[`partition‐sample‐data‐mags`](https://github.com/bokulich-lab/q2-moshpit/wiki/partition%E2%80%90sample%E2%80%90data%E2%80%90mags)|Partition a [`SampleData[MAGs]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BMAGs%5D) artifact.|
|[`partition‐feature‐data‐mags`](https://github.com/bokulich-lab/q2-moshpit/wiki/partition%E2%80%90feature%E2%80%90data%E2%80%90mags)|Partition a [`FeatureData[MAG]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BMAG%5D) artifact.|

#### Collate
The collate-actions do the exact opposite. They take a collection of artifacts of the same semantic type and aggregate them into one artifact. Usually one uses these actions after having partitioned and processed data to collect it again under the same file. 

| Action      | Description |
| ----------- | ----------- |
|[`collate-orthologs`](https://github.com/bokulich-lab/q2-moshpit/wiki/collate%E2%80%90orthologs)|Collate [`SampleData[BLAST6]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BBLAST6%5D)s.|
|[`collate-annotations`](https://github.com/bokulich-lab/q2-moshpit/wiki/collate%E2%80%90annotations)|Collate  [`FeatureData[NOG]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BNOG%5D)s.|
|[`collate‐sample‐data‐mags`](https://github.com/bokulich-lab/q2-moshpit/wiki/collate%E2%80%90sample%E2%80%90data%E2%80%90mags)|Collate [`SampleData[MAGs]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BMAGs%5D)s.|
|[`collate‐feature‐data‐mags`](https://github.com/bokulich-lab/q2-moshpit/wiki/collate%E2%80%90feature%E2%80%90data%E2%80%90mags)|Collate [`FeatureData[MAG]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BMAG%5D)s.|

### Relevant Actions Outside of `q2-mosphit`
The Qimme2 CLI offers some very useful tools for you to interact, create, and inspect artifacts. We list some that we think are particularly relevant.

| Action      | Description |
| ----------- | ----------- |
|[`qiime tools import`](https://github.com/bokulich-lab/q2-moshpit/wiki/Importing-and-Exporting-Data-into-Qiime2#import)|Import data into a Qimme2 artifact.|
|[`qiime tools extract`](https://github.com/bokulich-lab/q2-moshpit/wiki/Importing-and-Exporting-Data-into-Qiime2#extract)|Extract data from a Qiim2 artifact.|
|[`qiime tools citations`](https://github.com/bokulich-lab/q2-moshpit/wiki/qiime-tools-citations)|List citations relevant to the creation of an artifact.|
