## A Short Introduction to Semantic Types
Inputs and outputs in Qiime2 are compressed files with specific structures and contents. Only these special compressed files (called **artifacts** in Qiime 2 terminology) can be used or produced by Qiime2 **actions**, which are programs that fetch, transform, or analyze the data contained in the artifacts. The structure and contents of a given artifact are constrained by its associated semantic type. Qiime2 uses semantic types to check that only valid inputs are used and/or that valid outputs are produced for a given action.

> See Qiime2 Documentation on [semantic types](https://docs.qiime2.org/2024.2/semantic-types/) and [actions](https://docs.qiime2.org/2024.2/concepts/#methods-and-visualizers:~:text=Methods%20and%20visualizers%C2%B6) for more information.

Below we list some semantic types that are especially relevant to `q2-moshpit` actions (semantic types are actually implemented in a different repository; [`q2-types`](https://github.com/qiime2/q2-types)). By providing this information we hope to help users navigate their way through the functionality that `q2-moshpit` offers. The links below will take you to semantic-type information pages, each of which contains the following sections:

- **Short description** of the contents of artifacts with the given semantic type.
- **Artifact Format**: The Python class that defines the given semantic type. Inside this class, the expected folder structure as well as the names of the files that the artifact should have are defined.
- **Expected Folder Structure**: Tree diagram of a folder and files that could comply with the given semantic type.
- **Where to find <`semantic-type-name`>**: list actions where the given semantic type is used, either as input, output, or both. 

Lastly, below you will find semantic types grouped by their corresponding [composite type](https://dev.qiime2.org/latest/storing-data/types/#:~:text=computers%20can%20use.-,Defining%20a%20Type,and%20dining%20utensils.%20Let%E2%80%99s%20define%20some%20composite%20types%20to%20group%20them%3A,-Dining%20%3D%20SemanticType), which is just another semantic type that is used to group related semantic types.

## Semantic Type Documentation
### `SampleData`
Data organized by sample.

- [`SampleData[MAGs]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BMAGs%5D)
- [`SampleData[Contigs]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BContigs%5D)
- [`SampleData[BLAST6]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BBLAST6%5D)
- [`SampleData[SequencesWithQuality]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BSequencesWithQuality%5D)
- [`SampleData[PairedEndSequencesWithQuality]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BPairedEndSequencesWithQuality%5D)
- [`SampleData[Kraken2Reports]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BKraken2Reports%5D)
- [`SampleData[Kraken2Outputs]`](https://github.com/bokulich-lab/q2-moshpit/wiki/SampleData%5BKraken2Outputs%5D)

### `FeatureData`
Data organized by feature (e.g. MAGs, sequences, taxonomy).

- [`FeatureData[MAG]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BMAG%5D)
- [`FeatureData[NOG]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BNOG%5D)
- [`FeatureData[ProteinSequence]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BProteinSequence%5D)
- [`FeatureData[Taxonomy]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BTaxonomy%5D)
- [`FeatureData[Sequence]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BSequence%5D)
- [`FeatureData[Kraken2Outputs]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BKraken2Outputs%5D)
- [`FeatureData[Kraken2Reports]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureData%5BKraken2Reports%5D)

### `GenomeData`
- [`GenomeData[Loci]`](https://github.com/bokulich-lab/q2-moshpit/wiki/GenomeData%5BLoci%5D)
- [`GenomeData[Genes]`](https://github.com/bokulich-lab/q2-moshpit/wiki/GenomeData%5BGenes%5D)
- [`GenomeData[Proteins]`](https://github.com/bokulich-lab/q2-moshpit/wiki/GenomeData%5BProteins%5D)

### `FeatureTable`
- [`FeatureTable[Frequency]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureTable%5BFrequency%5D)
- [`FeatureTable[PresenceAbsence]`](https://github.com/bokulich-lab/q2-moshpit/wiki/FeatureTable%5BPresenceAbsence%5D)

### `ReferenceDB`
Reference databases.

- [`ReferenceDB[BuscoDB]`](https://github.com/bokulich-lab/q2-moshpit/wiki/ReferenceDB%5BBuscoDB%5D)
- [`ReferenceDB[Diamond]`](https://github.com/bokulich-lab/q2-moshpit/wiki/ReferenceDB%5BDiamond%5D)
- [`ReferenceDB[Eggnog]`](https://github.com/bokulich-lab/q2-moshpit/wiki/ReferenceDB%5BEggnog%5D)
- [`ReferenceDB[EggnogProteinSequences]`](https://github.com/bokulich-lab/q2-moshpit/wiki/ReferenceDB%5BEggnogProteinSequences%5D)
- [`ReferenceDB[NCBITaxonomy]`](https://github.com/bokulich-lab/q2-moshpit/wiki/ReferenceDB%5BNCBITaxonomy%5D)
- [`KaijuDB`](https://github.com/bokulich-lab/q2-moshpit/wiki/KaijuDB)
- [`BrackenDB`](https://github.com/bokulich-lab/q2-moshpit/wiki/BrackenDB)
- [`Kraken2DB`](https://github.com/bokulich-lab/q2-moshpit/wiki/Kraken2DB)

### `ProfileHMM`
Profile hidden Markov Models for protein sequences.

- [`ProfileHMM[MultipleProtein]`](https://github.com/bokulich-lab/q2-moshpit/wiki/ProfileHMM%5BMultipleProtein%5D)
- [`ProfileHMM[PressedProtein]`](https://github.com/bokulich-lab/q2-moshpit/wiki/ProfileHMM%5BPressedProtein%5D)

### Varia
- [`DistanceMatrix`](https://github.com/bokulich-lab/q2-moshpit/wiki/DistanceMatrix)
- [`Kraken2DBReport`](https://github.com/bokulich-lab/q2-moshpit/wiki/Kraken2DBReport)
- [`EggnogHmmerIdmap`](https://github.com/bokulich-lab/q2-moshpit/wiki/EggnogHmmerIdmap)