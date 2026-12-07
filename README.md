<div align="center">

# 🌱 Sustainability of vegetarian and vegan diets

**A 19-page paper on how plant-based diets affect human health and the environment, and on why people adopt them.**

[**Read the paper (PDF)**](sustainability-vegetarian-vegan-diets.pdf) · [What's inside](#whats-inside) · [Method](#method) · [Figures](#figures)

![Erasmus](https://img.shields.io/badge/Erasmus-2025-003399)
![Østfold University College](https://img.shields.io/badge/Østfold_University_College-Halden,_Norway-0B5394)
![Course](https://img.shields.io/badge/course-ITI42824--1-555)
![Pages](https://img.shields.io/badge/paper-19_pages-2E7D4F)
![LaTeX](https://img.shields.io/badge/written_in-LaTeX-008080?logo=latex&logoColor=white)

![Theory of Planned Behaviour model used in the paper](docs/images/tpb-model.png)

</div>

Paper for the *Sustainable Entrepreneurship and Technological Innovation* course (ITI42824-1), written by
Jad Mahmoud during an Erasmus semester at Østfold University College, Norway (April 2025).

## What's inside

| Section | Pages | Content |
|---|---|---|
| **Introduction and research questions** | 1-2 | three questions: health and nutrition, environmental consequences, socio-economic and cultural influences |
| **Literature review** | 3-8 | health and nutrition (vitamin B12, calcium, protein, common misconceptions), environmental impact and biodiversity (emissions, freshwater, deforestation in Brazil, resource use), socio-economic and cultural factors, and plant-based food systems seen through the Sustainable Development Goals (SDG 2, 3, 12, 13, 15) and ESG criteria |
| **Theoretical framework** | 9 | the Theory of Planned Behaviour: attitudes, subjective norms and perceived behavioural control, to explain why people adopt plant-based diets |
| **Method** | 9-11 | a two-phase approach: a survey on personal beliefs and eating habits, then integration with public data and machine learning |
| **Limitations, future work and conclusions** | 12-13 | self-reported data, data integration, need for cross-validation and longitudinal studies |
| **Appendix A: survey** | 14-16 | the full questionnaire (demographics, dietary behaviour, TPB constructs on a 1-5 Likert scale, open feedback) |

## Method

The study is designed as a proposal: the paper describes the survey and the analysis, it does not report collected data.

```mermaid
flowchart LR
    A["Phase 1: survey<br/>demographics, current diet,<br/>TPB items on a 1-5 scale<br/>(about 385 responses for 95% CI, ±5%)"] --> C["Hybrid dataset<br/>matched by region"]
    B["Public data<br/>FAO, Eurostat,<br/>Global Dietary Database"] --> C
    C --> D["Clustering<br/>K-means, DBSCAN:<br/>consumer profiles"]
    C --> E["Prediction<br/>Random Forest, Gradient Boosting:<br/>likelihood of adopting the diet"]
    C --> F["Interaction tests<br/>do socio-economic conditions<br/>moderate the TPB drivers?"]
```

## Figures

The paper has no figures of its own: the images below are a diagram of its theoretical model, a chart of numbers it
quotes, and a crop of its appendix.

| Environmental figures quoted in the literature review (pp. 4 and 7) |
|---|
| ![Environmental figures quoted in the paper](docs/images/environmental-figures.png) |

| Survey, appendix A (p. 15) |
|---|
| ![Part of the survey questionnaire](docs/images/survey-page.png) |

The TPB diagram at the top maps each construct to the survey items that measure it (pp. 9-10 and 14-16).

## Built with

Written in LaTeX. The figures in `docs/images/` were drawn with matplotlib from the text of the paper, and the survey
crop was rendered from the PDF with PyMuPDF.

## Credits

Written by Jad Mahmoud for the ITI42824-1 *Sustainable Entrepreneurship and Technological Innovation* course,
Østfold University College (Halden, Norway), Erasmus semester, April 2025.
