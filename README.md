<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e1b4b,50:4c1d95,100:7c3aed&height=200&section=header&text=Bishal%20Samanta&fontSize=54&fontColor=ffffff&fontAlignY=34&desc=Computational%20Biologist%20%C2%B7%20Spatial%20Omics%20and%20Machine%20Learning&descSize=16&descAlignY=54&animation=fadeIn" width="100%" alt="Bishal Samanta, computational biologist, spatial omics and machine learning" />

<a href="https://bsa674.github.io">
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=21&pause=1200&color=A78BFA&center=true&vCenter=true&width=700&lines=I+read+biology+with+machines;Data+Science+Center+%C2%B7+EMBL+Heidelberg;Spatial+transcriptomics+and+tissue+imaging;Did+the+model+learn+biology+or+a+shortcut%3F" alt="I read biology with machines. Data Science Center, EMBL Heidelberg." />
</a>

<br/><br/>

<a href="https://bsa674.github.io"><img src="https://img.shields.io/badge/Portfolio-7C3AED?style=for-the-badge&logo=aboutdotme&logoColor=white" alt="Portfolio" /></a>
<a href="https://bsa674.github.io/cv.html"><img src="https://img.shields.io/badge/CV-6D28D9?style=for-the-badge&logo=readthedocs&logoColor=white" alt="CV" /></a>
<a href="https://scholar.google.com/citations?user=66M6sysAAAAJ&hl=en"><img src="https://img.shields.io/badge/Google_Scholar-5B21B6?style=for-the-badge&logo=googlescholar&logoColor=white" alt="Google Scholar" /></a>
<a href="https://www.linkedin.com/in/bsa674/"><img src="https://img.shields.io/badge/LinkedIn-4C1D95?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:bsamanta674@gmail.com"><img src="https://img.shields.io/badge/Email-1e1b4b?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

</div>

---

## About

I'm a computational biologist at **EMBL's Data Science Center** in Heidelberg, working on spatial omics and machine learning.

- **Spatial transcriptomics:** I work on an in-situ transcriptomics pipeline covering image registration and transcript spot detection, packaged as Nextflow workflows.
- **Tissue imaging:** I develop deep learning methods that combine 3D X-ray imaging with light sheet microscopy of the same tissue.

I came to EMBL as a **Theory@EMBL Fellow** for my master's thesis. Before that I worked on protein evolution and structure at the Max Planck Institute in Göttingen, RNA 3D structure at IIMCB Warsaw, and antibiotic resistance at the University of Delhi.

I am most interested in representation learning: what a model picks up from biological data when nobody tells it what to look for, and how to test that honestly.

**Open to** PhD positions, machine learning scientist roles, and research collaborations in computational biology and bioimage analysis.

---

## Papers

- **Cnidarian oocytes reveal conserved actin-driven mechanisms of female meiosis**<br/>
  Vadapalli, Y., Bhattacharyya, K., Lambert, S., **Samanta, B.**, Politi, A. Z., Klumpp, S. & Lenart, P.<br/>
  *bioRxiv*, 2026. Preprint, not yet peer reviewed. [10.64898/2026.09.16.751942](https://doi.org/10.64898/2026.09.16.751942)

- **An explainable machine learning pipeline for prediction of antimicrobial resistance in *Pseudomonas aeruginosa***<br/>
  Jain, A.\*, Dabburu, G. R.\*, **Samanta, B.**, Singhal, N. & Kumar, M. (\*equal first authors)<br/>
  *Bioinformatics Advances* 5(1), vbaf190, 2025. [10.1093/bioadv/vbaf190](https://doi.org/10.1093/bioadv/vbaf190)

BibTeX and posters are on [my papers page](https://bsa674.github.io/publications.html).

---

## Featured Projects

### [hest-expression](https://github.com/bsa674/hest-expression)

Predicts spatial gene expression in breast cancer from H&E histology, using frozen pathology foundation models.

- Ridge regression on H-optimus-0 embeddings reaches a mean per-gene Pearson correlation of **0.61** in held-out patients, against 0.54 for Phikon. This covers 50 high-variance genes in four patients.
- Tests whether tissue context or measured RNA adds anything, with controls fixed before the results were seen.
- Includes a Nextflow workflow, a prediction API with Docker, and an interactive results page.

`PyTorch` `Foundation models` `Spatial transcriptomics` `Nextflow` `Docker`

### [Spatial Omics Handbook](https://bsa674.github.io/spatial-omics-handbook/)

A free handbook for people new to the field, with 3D scenes, interactive figures and worked examples in Python and R. Written with AI assistance and not reviewed by an expert, so check its sources. [Source](https://github.com/bsa674/spatial-omics-handbook)

`Spatial omics` `Python` `R` `JavaScript`

### More projects

| Project | What it does | Tools |
|:---|:---|:---|
| [The Deep Learners](https://github.com/bsa674/The-Deep-Learners) | One shared BERT encoder for sentiment, similarity and paraphrase detection, plus BART for writing paraphrases. I led the team of three. | PyTorch, BERT, BART |
| [Castor](https://github.com/bsa674/CRISPR-Guide-RNA-Design-Tool) | Finds CRISPR guide RNAs in a sequence, ranks them with a pretrained efficacy model and notes how each one folds. Team project. | Python, RNA folding |
| [Airbnb Barcelona](https://github.com/bsa674/AirBnB_Barcelona) | Predicts prices from tables, calendars, review sentiment, maps and photos, comparing several models with a stacked ensemble. | XGBoost, LightGBM, CatBoost |
| Cancer type from microbiome data | Compares tree ensembles and a deep network on TCGA-derived data across four normalisations. Best setup: balanced accuracy 0.72, AUC 0.95. | Gradient boosting, MLP |
| Allergenic protein classification | Ensemble voting classifier on motif and physicochemical features, with 10-fold cross-validation. | scikit-learn |
| Small RNAs in *Salmonella enterica* | Predicts sRNA-related function from clustering and structural features. Poster, 2024. | ViennaRNA, CD-HIT |

---

## Research Experience

### Technical Trainee, Data Science Center · EMBL
`Nov 2026 to now` · `Heidelberg, Germany`

- Work on an in-situ transcriptomics pipeline: image registration and transcript spot detection, as Nextflow workflows
- Develop deep learning methods that combine 3D X-ray imaging with light sheet microscopy of the same tissue

### Theory@EMBL Fellow, MSc thesis · EMBL
`May to Oct 2026` · `Heidelberg, Germany` · with Gautam Dey and Constantin Pape

- Applied pretrained vision models, without fine-tuning, to 3D expansion microscopy of centrin in microbial eukaryotes
- Ran the analysis on a Slurm GPU cluster and built an interactive dashboard to explore it
- Results are not public yet

### Student Research Assistant · Max Planck Institute for Multidisciplinary Sciences
`Jan 2025 to Apr 2026` · `Göttingen, Germany` · lab of Peter Lenart

- Studied the conserved function of exportin-6 in the jellyfish *Clytia hemisphaerica*, for a study of oocyte meiosis
- Resolved three fragmented database entries into a single gene model
- Profiled its expression across 15 life-cycle stages and predicted the *Clytia* and *Xenopus* structures with AlphaFold
- Co-authored the [bioRxiv preprint](https://doi.org/10.64898/2026.09.16.751942)

### ERASMUS+ Research Intern · IIMCB
`Oct to Dec 2025` · `Warsaw, Poland`

- Built a meta-server for RNA 3D structure prediction that integrates Boltz, DRFold2, Protenix and RhoFold+
- Wrote the Python pipeline that turns their predictions into distance restraints and drives SimRNA simulations

### Bioinformatics Research Intern · University of Delhi
`May to Jul 2023` · `New Delhi, India`

- Developed a pipeline that predicts antibiotic resistance in *Pseudomonas aeruginosa* with over 90% accuracy
- Used SHAP to identify the genomic features behind each prediction
- Co-authored the [paper in *Bioinformatics Advances*](https://doi.org/10.1093/bioadv/vbaf190)

---

## Education, Awards and Training

| | |
|:---|:---|
| **2024 to 2026** | MSc Computational Biology and Bioinformatics, University of Göttingen. GPA 1.3 (German scale, 1.0 is highest) |
| **2020 to 2024** | BTech Biotechnology, NIT Durgapur. GPA 4.0/4.0, First Class with Distinction |
| **2026** | Theory@EMBL Fellowship, EMBL Heidelberg |
| **2025** | Erasmus+ Fellowship, for research at IIMCB Warsaw |
| **Jul 2026** | Lisbon Machine Learning Summer School (LxMLS), Instituto Superior Técnico |
| **Aug 2025** | Summer School in Applied Deep Learning in Bioinformatics, University of Copenhagen |

---

## Tech Stack

<img src="https://skillicons.dev/icons?i=python,r,java,bash,pytorch,sklearn,docker,git,linux,anaconda&theme=dark" alt="Python, R, Java, Bash, PyTorch, scikit-learn, Docker, Git, Linux, Conda" />

- **Machine learning:** representation and self-supervised learning, vision foundation models, transformers, VAEs, graph neural networks, biological language models, ensembles, SHAP
- **Imaging:** 3D, expansion and light sheet microscopy, X-ray imaging, image registration, spot detection
- **Omics and structure:** spatial and bulk transcriptomics, AlphaFold, RNA 3D structure prediction, SimRNA
- **Workflows:** Nextflow, Slurm, Conda, Jupyter, Streamlit, Plotly

---

## GitHub Analytics

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=bsa674&show_icons=true&hide_rank=true&count_private=true&include_all_commits=true&bg_color=0D1117&title_color=A78BFA&text_color=C4B5FD&icon_color=8B5CF6&border_color=4C1D95&border_radius=10" height="170" alt="GitHub statistics" />
<img src="https://streak-stats.demolab.com?user=bsa674&background=0D1117&ring=A78BFA&fire=7C3AED&currStreakLabel=C4B5FD&sideLabels=C4B5FD&dates=8B5CF6&sideNums=A78BFA&currStreakNum=A78BFA&border=4C1D95&border_radius=10" height="170" alt="GitHub contribution streak" />

<br/><br/>

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=bsa674&layout=compact&langs_count=8&bg_color=0D1117&title_color=A78BFA&text_color=C4B5FD&border_color=4C1D95&border_radius=10" height="160" alt="Most used languages" />

<br/><br/>

<img src="https://raw.githubusercontent.com/bsa674/bsa674/output/snake-dark.svg" width="100%" alt="Animated snake moving across the GitHub contribution graph" />

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,50:4c1d95,100:1e1b4b&height=140&section=footer" width="100%" alt="" />

</div>
