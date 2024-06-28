Here we will assume that you already have a `mags.qza` artifact to work with. The run-time estimates are based on the dereplicated (TODO: link to dereplication tutorial) version of the `mags.qza` artifact from the [Generate MAGs from Reads tutorial](https://github.com/bokulich-lab/q2-moshpit/wiki/Generate-MAGs-from-Reads).

The process of functionally annotating your MAGs or contigs will involve several actions, more or less depending on what reference databases you want to use. The process can be broadly conceptualized into 3 stages: 

1. Downloading or building the reference database
2. Searching your contigs or MAGs for homologs against a reference database
3. Functionally annotating the search hits against the eggNOG database

<details><summary><h2>1. Downloading or Building the Reference Database</h2></summary>

Homologs can be found by comparing sequences to reference databases (e.g. [Diamond](https://github.com/bbuchfink/diamond), [HMMER](https://github.com/EddyRivasLab/hmmer), and [MMseqs2](https://github.com/soedinglab/MMseqs2)). Below you will find several options for fetching or constructing one of these reference databases. Feel free to choose the one that best fits your needs. 

<details><summary><h3>Create a Diamond Database</h3></summary>
You must choose whether to download the complete Diamond reference database, only a portion of it (i.e. for a given taxon), or whether to create a custom database from user-provided protein sequences.  

<details><summary><h4>Download the Full Database (All Taxa) (✅ runs)</h4></summary>

Use the [`fetch-diamond-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90diamond%E2%80%90db) action to download and save the full Diamond reference database. 
> ⚠️ At least 18 GB of free storage space is required to run this
  action.
> Runtime: 17 minutes
```bash
qiime moshpit fetch-diamond-db \
   --o-diamond-db diamond_db.qza
```
</details>

<details><summary><h4>Download Database for a Specific Taxon</h4></summary>

Use the [`fetch-eggnog-proteins`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90eggnog%E2%80%90proteins) action to download and save the eggNOG protein database. 
> ⚠️ At least 18 GB of free storage space in your machine is required to run this.
First, we must download the eggNOG protein sequence database.
```bash
qiime moshpit fetch-eggnog-proteins \
   --o-eggnog-proteins eggnog_proteins.qza
```

Now we can use this database to construct a Diamond database for a specific taxon, using the [`build-eggnog-diamond-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/build%E2%80%90eggnog%E2%80%90diamond%E2%80%90db) action. The `--p-taxon` parameter specifies the taxon ID number for which to build the database (here 2 = Bacteria). 
```bash
qiime moshpit build-eggnog-diamond-db \
   --i-eggnog-proteins eggnog_proteins.qza \
   --p-taxon 2 \
   --o-diamond-db diamond_db.qza \
   --verbose
```
</details>

<details><summary><h4>Create a Diamond Database from a Custom Protein Database</h4></summary>

<details><summary><h5>Optional</h4></summary>

If you want the resulting Diamond database to have taxonomy features, first download the NCBI taxonomy database using the [`fetch-ncbi-taxonomy`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90ncbi%E2%80%90taxonomy) action. 
> ⚠️ At least 30 GB of free storage space is required to run this action.
```bash
qiime moshpit fetch-ncbi-taxonomy \
   --o-taxonomy taxonomy.qza
   --verbose
```

If you don't want taxonomy features just skip this step.
</details>

Now if you chose this option it's because you have a protein reference database that you would like to use to construct the Diamond database. Collect (if you have not already) all of your sequences in the same fasta file and import it into a Qiime2 artifact with the [`FeatureData[ProteinSequence]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BProteinSequence%5D) semantic type.
```bash
qiime tools import \
   --input-path my_proteins.fasta \
   --output-path my_proteins.qza \
   --type "FeatureData[ProteinSequence]"
   --verbose
```

Now, construct a Diamond reference database using the [`build-custom-diamond-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/build%E2%80%90custom%E2%80%90diamond%E2%80%90db) action.
> If you decided to include taxonomy information in your database (i.e. the optional step above) don't forget to include a `--i-taxonomy taxonomy.qza` line in the command below. 
```bash
qiime moshpit build-custom-diamond-db \
   --i-seqs my_proteins.qza \
   --o-diamond-db diamond.qza \
   --verbose
```

</details>

</details>

<details><summary><h3>Create a HMMER Database (runs ✅)</h3></summary>

Use the [`fetch-eggnog-hmmer-db`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90eggnog%E2%80%90hmmer%E2%80%90db) action to construct a HMMER database for a specific taxon. The --p-taxon-id parameter specifies the taxon ID number for which to build the database (here 2 = Bacteria).

> ⚠️ At least 80 GB of free storage space is required to run this action. Runtime: TODO

```bash
qiime moshpit fetch-eggnog-hmmer-db \
   --p-taxon-id 1100069 \
   --output-dir hmmr_db_1100069 \
   --verbose
```

</details>
</details>

<details><summary><h2>2. Searching for Homologues</h2></summary>
Search for hologosues by checking your sequences against a reference database. 

<details><summary><h3>Diamond Search (✅ runs)</h3></summary>

> Aprox runntime: 60 minutes

Search for homologs in your MAGs or contigs by comparing them against a Diamond database. Do this by using the [`eggnog-diamond-search`](https://github.com/bokulich-lab/q2-moshpit/wiki/eggnog%E2%80%90diamond%E2%80%90search) action.

```bash
qiime moshpit eggnog-diamond-search \
   --i-sequences mags.qza \
   --i-diamond-db diamond_db.qza \
   --o-eggnog-hits hits.qza \
   --o-table table.qza \
   --parallel \
   --p-num-partitions 5 \
   --p-num-cpus 7 \
   --verbose
```
</details>

<details><summary><h3>HMMER Search</h3></summary>

Search for homologs in your MAGs or contigs by comparing them against a HMMER database. Do this by using the [`eggnog-hmmer-search`](https://github.com/bokulich-lab/q2-moshpit/wiki/eggnog%E2%80%90hmmer%E2%80%90search) action.
```bash
qiime moshpit eggnog-hmmer-search \
   --i-fastas hmmr_db_2/fastas.qza \
   --i-idmap hmmr_db_2/idmap.qza \
   --i-pressed-hmm-db hmmr_db_2/pressed_hmm_db.qza \
   --i-sequences mags.qza \
   --o-eggnog-hits hits.qza \
   --o-table table.qza \
   --p-num-cpus 7 \
   --p-num-partitions 4 \
   --parallel \
   --verbose 
```
</details>
</details>

<details><summary><h2>3. Functional Annotation</h2></summary>

Fetch the eggNOG database with the [fetch‐eggnog‐db](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90eggnog%E2%80%90db) action. 
> ⚠️ At least 80 GB of storage space is required to run this action.
```bash
qiime moshpit fetch-eggnog-db \
   --o-eggnog-db eggnog.db \
   --verbose
```

Annotate the hits from the previous stage against the eggNOG database with the [`eggnog-annotate`](https://github.com/bokulich-lab/q2-moshpit/wiki/eggnog%E2%80%90annotate) action.
```bash
qiime moshpit eggnog-annotate \
   --i-eggnog-hits hits.qza \
   --i-eggnog-db eggnog_db.qza \
   --o-ortholog-annotations annotations.qza \
   --verbose
```
</details>