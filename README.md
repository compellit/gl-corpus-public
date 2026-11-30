# gl-corpus-public
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22251987.svg)](https://doi.org/10.5281/zenodo.22251987)

TEI versions created at the [COMPEL](https://compellit.github.io) project, based on sources allowing redistribution.

The poems bear the following prosodic information, obtained automatically with the GALAPAGOS toolkit (Galician Automatic Poetry Analysis System), which consists of NLP-based tools developed in the project:

- Metrical scansion, with [Gama](https://github.com/compellit/gama).
- Enjambment, following the typology and method in [Haider et al. (2026)](https://doi.org/10.1017/chr.2026.10050). See `encodingDesc` for a description. Labeling is done with [Genja](https://github.com/compellit/genja), a fine-tuned transformer model.
- Rhyme scheme, with letter-based notation, with [Gators](https://github.com/compellit/gators).
- Stanza types, with [Gators](https://github.com/compellit/gators). The typology is listed in the rule titled "Stanza type inventory" in the [schema](https://github.com/compellit/corpus-schema/blob/main/compel-schema.odd).

An `encodingDesc` in the TEI header gives more details.

The project ODD is at the following location: [schema](https://github.com/compellit/corpus-schema/blob/main/compel-schema.odd).

A user interface giving access to the tools is deployed at https://prf2.org/galapagos/.

The corpus can be explored, with its annotations, at https://galapavis.app.citius.gal.

## Citation

Ruiz Fabo, P., Alonso Pérez, A., Moreau, P. (2026). Compel Corpus: Galician 19th-century Poetry from Public Sources. CiTIUS - USC. https://doi.org/10.5281/zenodo.22251987