# Cross-Level Knowledge Organization of Acupuncture Effects — Datasets & Ontology

This repository hosts the structured datasets and ontology artifacts underpinning:

> Wang, X., Lei, L., Shen, T., & Chen, X. (2026). *Cross-Level Knowledge Organization of Acupuncture Effects: A Unified Semantic Framework*. Knowledge Organization (Special Issue on KOE).

The data span acupuncture research publications from 1956 to 2020 and cover three evidence types: randomized controlled trials (RCTs), animal experiments, and translational clinical studies. The complete unified knowledge graph and the ACTO ontology are also integrated into the publicly accessible **[Acupuncture Effect Data Platform](https://acupuncture.cintcm.com)**, hosted by the Institute of Information on Traditional Chinese Medicine, China Academy of Chinese Medical Sciences.

## Contents

```
data/
├── rct.xlsx                             # 11,473 RCT publications (5 sheets)
├── animal_experiments.xlsx              # 20,150 animal-experiment records
├── translational_studies.xlsx           # 11,444 translational-clinical records
└── animal_model_disease_mapping.csv     # animal-model → ICD-11 disease mapping (bridges cross-level evidence)
```

### Field summary

| File | Key fields |
|---|---|
| `rct.xlsx` | publication id, title, disease, sample size, acupoint, stimulation method, needling method, retention time, course, syndrome, symptom, clinical outcome indicators |
| `animal_experiments.xlsx` | publication id, animal species, model name, pathological state, acupoint, stimulation method, molecular indicators, cellular/tissue indicators, micro-functional indicators, change direction |
| `translational_studies.xlsx` | publication id, disease, acupoint, stimulation method, functional-assessment indicators, micro-functional indicators, molecular indicators |
| `animal_model_disease_mapping.csv` | animal model name ↔ ICD-11 human disease code (the `models` relation in ACTO) |

All acupoints are aligned with the WHO Standard Acupuncture Point Locations in the Western Pacific Region (WHO-RA); diseases are aligned with ICD-11.

## Data cleaning note

To respect third-party copyrights in source publications, the following columns have been **removed** from the public release: `作者` (authors), `作者单位` (affiliations), `摘要` (abstracts), `关键词` (keywords), `基金` (funding notes), and internal editorial flags. Bibliographic identifiers (publication id, title, journal) are retained to support citation lookup. Readers who require these excluded columns for legitimate research should contact the corresponding author of the paper.

## License

The datasets in this repository are released under the **Creative Commons Attribution 4.0 International License (CC-BY-4.0)**. You may share and adapt the data for any purpose, provided you cite the paper above and attribute the Applied Methodology Division, Institute of Information on Traditional Chinese Medicine, China Academy of Chinese Medical Sciences.

## Citation

```bibtex
@article{wang2026acupuncture,
  title   = {Cross-Level Knowledge Organization of Acupuncture Effects: A Unified Semantic Framework},
  author  = {Wang, Xi and Lei, Lei and Shen, Tian and Chen, Xi},
  journal = {Knowledge Organization},
  year    = {2026},
  note    = {Special Issue on Knowledge Organization Ecosystem}
}
```

## Acknowledgement

The underlying acupuncture effects data were provided by the **Applied Methodology Division, Institute of Information on Traditional Chinese Medicine, China Academy of Chinese Medical Sciences**.

## Contact

Corresponding author: Tian Shen — shentian025@njucm.edu.cn
