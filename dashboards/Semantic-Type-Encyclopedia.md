"QIIME 2 uses a combination of types and formats to represent: what data means and how to use it." See [Qiime2 Documentation on Semantic Types](https://dev.qiime2.org/latest/storing-data/types/) for more information.

Below we list some semantic types that are especially relevant to `q2-moshpit`.

## `SampleData`
Data organized by sample.

- [`SampleData[MAGs]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BMAGs%5D)
- [`SampleData[Contigs]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BContigs%5D)

## `ReferenceDB`
Reference databases needed to run several actions.

- [`ReferenceDB[BuscoDB]`](https://github.com/bokulich-lab/q2-moshpit/wiki/ReferenceDB%5BBuscoDB%5D)

## `FeatureData`
Data organized by features (e.g. MAGs, sequences, taxonomy).

- [`FeatureData[MAG]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BMAG%5D)

## `GenomeData`
- [`GenomeData[Loci]`](https://github.com/bokulich-lab/q2-moshpit/wiki/GenomeData%5BLoci%5D)
- [`GenomeData[Genes]`](https://github.com/bokulich-lab/q2-moshpit/wiki/GenomeData%5BGenes%5D)
- [`GenomeData[Proteins]`](https://github.com/bokulich-lab/q2-moshpit/wiki/GenomeData%5BProteins%5D)