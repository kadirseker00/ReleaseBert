# ReleaseBert

## Can BERT classify the changes described in software release notes?

The study classifies individual changes from Firefox, Thunderbird, Slack and OBS Project release notes. The reported BERT accuracy was 86% on the study evaluation set. ELI5 was used to examine which words influenced predictions. Predicting a change type is one step toward automated versioning.

## Repository contents

This is a fork of [SortexYazilim/Bert](https://github.com/SortexYazilim/Bert). The [BERT notebook](Bert/bert_model_ktrain.ipynb) and [ELI5 notebook](Bert/bert_model_eli5.ipynb) explore release-note classification and explanations. The notebooks refer to `Release_Notes_v0_RawData.xlsx`. This fork provides related experiments. No specific commit has been verified as the exact run behind the published scores. The citation below identifies the related article. The original notebook history belongs to the upstream contributors.

## Cite the study

Abdulkadir Şeker (2023). [Classifying Release Notes Explanations using BERT: An Initial Step to Automatic Versioning in Distributed Software Development](https://doi.org/10.24012/dumf.1345893). *DÜMF Mühendislik Dergisi · 14 (4) · 629–638*.

[Publication](https://doi.org/10.24012/dumf.1345893) · [Web page](https://kadirseker00.github.io/ReleaseBert/) · [BibTeX](CITATION.bib) · [Citation File Format](CITATION.cff)

DOI: [10.24012/dumf.1345893](https://doi.org/10.24012/dumf.1345893) · [Publication index](https://kadirseker00.github.io/research-publications/release-bert/)

```bibtex
@article{release-bert2023,
  author = {Şeker, Abdulkadir},
  title = {{Classifying Release Notes Explanations using BERT: An Initial Step to Automatic Versioning in Distributed Software Development}},
  year = {2023},
  journal = {DÜMF Mühendislik Dergisi},
  volume = {14},
  number = {4},
  pages = {629--638},
  doi = {10.24012/dumf.1345893},
  url = {https://doi.org/10.24012/dumf.1345893}
}
```
