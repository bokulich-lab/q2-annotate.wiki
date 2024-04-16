Inputs and outputs in Qiime2 are zip files with specific structures and contents. Only these special zip files (called **artifacts** in Qiime 2 terminology) can be used or produced by Qiime2 **actions**, which are programs that fetch data, transform it, or analyze it. The structure and contents of a given artifact are constrained by its associated semantic type. Qiime2 uses semantic types to check that only valid inputs are used and/or that valid outputs are produced for a given action. 

Below we list some semantic types that are especially relevant to `q2-moshpit` actions. By providing this information we hope to help users navigate their way through the functionality that `q2-moshpit` offers. 

> See Qiime2 Documentation on [semantic types](https://docs.qiime2.org/2024.2/semantic-types/) and [actions](https://docs.qiime2.org/2024.2/concepts/#methods-and-visualizers:~:text=Methods%20and%20visualizers%C2%B6) for more information.

## `SampleData`
Data organized by sample.

- [`SampleData[MAGs]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BMAGs%5D)
- [`SampleData[Contigs]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BContigs%5D)

## `ReferenceDB`
Reference databases (needed to run several actions).

- [`ReferenceDB[BuscoDB]`](https://github.com/bokulich-lab/q2-moshpit/wiki/ReferenceDB%5BBuscoDB%5D)

## `FeatureData`
Data organized by feature (e.g. MAGs, sequences, taxonomy).

- [`FeatureData[MAG]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BMAG%5D)

## `GenomeData`
- [`GenomeData[Loci]`](https://github.com/bokulich-lab/q2-moshpit/wiki/GenomeData%5BLoci%5D)
- [`GenomeData[Genes]`](https://github.com/bokulich-lab/q2-moshpit/wiki/GenomeData%5BGenes%5D)
- [`GenomeData[Proteins]`](https://github.com/bokulich-lab/q2-moshpit/wiki/GenomeData%5BProteins%5D)