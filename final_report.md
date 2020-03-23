# Project objective
* Create a **tissue-specific microRNA catalogue**.
* Implement 3 Functions: 
  * miRNA + confidence + tissue -> gene
  * gene + confidence + tissue -> miRNA
  * miRNA + gene + confidence + tissue -> info about tissue-specificity
# Paper summarys
* IID
* mirDIP v4.1
# Stage #1: Data collection 
* Three workflows:
  * [Agilent (microarray)](https://htmlpreview.github.io/?https://github.com/helen307/BCB330/blob/master/heart.nb.html)
  * Illumina (miRNA-seq)
  * Literature
## Normal tissues
| TISSUE | SERIES | novel/known | Source |
| ------------- | ------------- | ------------- | ------------- |
| bone | GSE28423 | ok, only known | A |
| bone marrow| GSE31376 | ok, only known | A |
| heart | GSE28954 | novel + known | A |
| kidney | GSE28283| novel + known | A |
| lung | GSE48414 | novel + known | A |
| mammary gland | GSE45666 | novel + known | A |
| ovary | GSE48485 | novel + known | A |
| pancreas | GSE43796 | novel + known | A |
| placenta | GSE29100 | only known | A |
| prostate | GSE64318 | too biased | A |
| salivary gland | GSE41268 | novel + known | A |
| adrenal gland | GSE105967/GSE105337 | Hiseq |
| brain | GSE68189 | RAW | Hiseq |
| testes | GSE59267 | YES, has ast | Hiseq |
| adipose tissue | GSE45159 | YES | Hiseq |
| prostate | GSE88094/GSE88227 | RAW | Hiseq |

* No result for: amygdala, dorso root ganglia, pituitary gland, small intestine, spleen, uterus

## Disease tissues

| TISSUE | SERIES | novel/known | Source |
| ------------- | ------------- | ------------- | ------------- |
| squamous cell carcinoma | publication | all novel |
| melanoma | GSE89438 | novel/known | Hiseq |
| pancreatic cancer|  GSE119014 | novel/known | Hiseq |
| liver cancer | [PMID:29587854](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5870816/) | all novel | publication |
| multiple myeloma | GSE94564 | RAW | |
| lymphoma| GSE92616 | RAW | |
| Alzheimer's disease | GSE48552 | novel/known | Hiseq |

* No result for: colorectal cancer, coronary artery disease, glioblastoma multiforme, colon carcinoma, stomach carcinoma, chronic lymphocytic leukemia, immune system cancer, prostate carcinoma, non-small cell lung carcinoma, breast carcinoma, urinary bladder cancer, atherosclerosis, rheumatoid arthritis, obstructive lung disease, schizophrenia, obesity

## Tissues not in IID
| tissue | PMID | novel/known | Source |
| ------------- | ------------- | ------------- | ------------- |
| Head and Neck Squamous Cell Carcinoma | [PMID: 31828039](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6890850/) | all novel | publication |
| Gastric Adenocarcinoma | [PMID: 31739401](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6888638/) | all novel |  publication |
| XIST | [PMID: 31419261](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6697314/) | all novel | publication |
| papillary thyroid carcinoma | [PMID: 30842597](https://www.nature.com/articles/s10038-019-0583-7) | all novel | publication |
| lung adenocarcinoma | [PMID: 27357447](https://onlinelibrary.wiley.com/doi/full/10.1002/path.4765) | all novel | publication |