A collection of profile Hidden Markov Models, each representing a group of related proteins.

## Artifact Format
```python
class ProfileHmmFileFmt(model.TextFileFormat):
    def _validate_(self, level: str):
        """
        Check http://eddylab.org/software/hmmer/Userguide.pdf
        section "HMMER profile HMM files" for full description of
        hmm file format.
        """
        parse_n_profiles = {"min": 3, "max": None}[level]
        tolerance = 0.0001

        with HMMFile(str(self)) as hmm_file:
            try:
                hmm_profiles = list(hmm_file)
            except TypeError as e:
                raise ValidationError(
                    "Found profiles with different alphabets.\n"
                    f"Printing pyhmmer error message: {e}"
                )

            if len(hmm_profiles) > 1 and self.single_profile:
                raise ValidationError(
                        f"Expected 1 profile, found {len(hmm_profiles)}."
                    )

            for hmm_profile in hmm_profiles[:parse_n_profiles]:
                hmm_profile.validate(tolerance=tolerance)

                if hmm_profile.alphabet.type.lower() != self.alphabet:
                    raise ValidationError(
                        "Found profile with alphabet "
                        f"{hmm_profile.alphabet.type.lower()}\n"
                        f"Expected alphabet: {self.alphabet}."
                    )

class ProteinProfileHmmFileFmt(ProfileHmmFileFmt):
    alphabet = "amino"

class ProteinMultipleProfileHmmFileFmt(ProteinProfileHmmFileFmt):
    single_profile = False
```

## Expected Folder Structure
```shell
data
└── <taxon_id>.hmm
```

## Where to find `ProfileHMM[MultipleProtein]`
- The [Functional Annotation of MAGs (or Contigs)](https://github.com/bokulich-lab/q2-moshpit/wiki/Functional-Annotation-of-MAGs-(or-Contigs)) tutorial.

Actions that produce or take `ProfileHMM[MultipleProtein]` artifacts:

### As Output
- [`fetch‐eggnog‐hmmer‐db`](https://github.com/bokulich-lab/q2-moshpit/wiki/fetch%E2%80%90eggnog%E2%80%90hmmer%E2%80%90db)

### As Input
- [`eggnog-hmmer-search`](https://github.com/bokulich-lab/q2-moshpit/wiki/eggnog%E2%80%90hmmer%E2%80%90search)



