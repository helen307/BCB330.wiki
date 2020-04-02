# Document objective
* To outline all the steps involved in the project
* Challenges are recorded in the work journal
# Project objective
* Create a **tissue-specific microRNA catalogue**.
* Implement 3 Functions: 
  * miRNA + confidence + tissue -> gene
  * gene + confidence + tissue -> miRNA
  * miRNA + gene + confidence + tissue -> info about tissue-specificity
# Paper summarys
* [IID](https://www.ncbi.nlm.nih.gov/pubmed/30407591)
* [mirDIP v4.1](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5753284/)
# Stage #1: Data collection 
* 3 workflows for 3 data sources:
  * [Agilent (microarray)](https://htmlpreview.github.io/?https://github.com/helen307/BCB330/blob/master/heart.nb.html)
  * Illumina (miRNA-seq)
  * Literature
## Normal tissues
| TISSUE | SERIES | novel/known | Source |
| ------------- | ------------- | ------------- | ------------- |
| bone ✔ | GSE28423 | ok, only known | A |
| bone marrow ✔ | GSE31376 | ok, only known | A |
| heart ✔ | GSE28954 | novel + known | A |
| kidney ✔ | GSE28283| novel + known | A |
| lung ✔ | GSE48414 | novel + known | A |
| mammary gland ✔ | GSE45666 | novel + known | A |
| ovary ✔ | GSE48485 | novel + known | A |
| pancreas ✔ | GSE43796 | novel + known | A |
| placenta ✔ | GSE29100 | only known | A |
| prostate ✔ | GSE64318 |  | A |
| salivary gland ✔ | GSE41268 | novel + known | A |
| adrenal gland | GSE105967/GSE105337 | Hiseq |
| brain | GSE68189 | RAW | Hiseq |
| testes ✔ | GSE59267 | YES, has ast | Hiseq |
| adipose tissue ✔ | GSE45159 | YES | Hiseq |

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
# Analyze tissue-specific miRNA
## Combine all processed expression tables
* **STEP #1: Overview of expression tables**

| miR | < tissue name > | number of samples |
| ------------- | ------------- | ------------- |
| hsa-let-7a | 2 | 4 |

* **STEP #2: Let user define expressivity**
  * Each series have different numbers of samples, can not decide a universal threshold.
  * How does it look like after users defined 

| miR | < tissue name > | 
| ------------- | ------------- |
| hsa-let-7a | 1 |

* **STEP #3: Collapse all defined tables into ONE**
  * The template is IID tissue names, downloaded from [IID website](http://iid.ophid.utoronto.ca)
  * miRNA: unique miRNA from all tables
  * Assignment: 0 for NO, 1 for YES, ? for DO NOT KNOW
  * How does it look like after combined

| miR | <tissue name #1> | <tissue name #2> | <tissue name #3> | <tissue name #x> | 
| ------------- | ------------- | ------------- | ------------- | ------------- |
| hsa-let-7a | 1 | ? | 0 | 1 | ? |

## Analyze combined tables
* **STEP #1: Add a column and Sum rowise**
  * Biological meaning: what percent of the miRNA is found in what number of tissues? In other words, are the miRNAs tissue-specific or general ones?
  * Result: Most of the miRNAs are tissue-specific. 42% miR only found in 1 tissue, 18% in 2 tissues, 15% in 3 tissues. (Total: 75%)
* **STEP #2: Add a row and Sum column wise**
  * Biological meaning: how many miRANs are in each tissue? In other words, are the miRNA normally distributed across tissues? Or some are more tissue specific, if so, in which tissue?
  * Result: more miRNAs are found in testes (14%), Alzheimer's disease (11%)

graph 1            |  graph 2 | graph 3: mir pie
:-------------------------:|:-------------------------:|:-------------------------:
<img src="https://github.com/helen307/BCB330/blob/master/images/mir-1.png" width="500" height="300" />  |  <img src="https://github.com/helen307/BCB330/blob/master/images/mir-2.png" width="500" height="300" />|<img src="https://github.com/helen307/BCB330/blob/master/images/label_mir_pie.png" width="500" height="300" /> 


## Analyze corresponding genes (using GTEx)
* **STEP #1: Identifier mapping**
  * Parameter: 
     * Ensembl version - GRCh38
     * Filter - ensembl_gene_id_version
  * General statistics
    * Total: 56200 genes
    * Mapped: 20699
    * Duplicated: 2
* **STEP #2: Filter for corresponding genes ONLY**
  * Use [mirDIP ver.4.1 API](http://ophid.utoronto.ca/mirDIP/) to query for unique gene symbols 
    * Unique genes: 15536
  * Unique genes in mirdip genes: 3386
* **STEP #3: Graph all GTEx gene info**
  * Result: 73% genes are found in none of the tissues
* **STEP #4: Graph into one**

graph 1            |  graph 2 | graph 3: getx pie
:-------------------------:|:-------------------------:|:-------------------------:
<img src="https://github.com/helen307/BCB330/blob/master/images/pre-mod-1.png" width="500" height="300" />  |  <img src="https://github.com/helen307/BCB330/blob/master/images/pre-2.png" width="500" height="300" /> |<img src="https://github.com/helen307/BCB330/blob/master/images/label_gtex_pie.png" width="500" height="300" /> 

## Analyze using IID
* As we can see, there are not a lot of tissues I found appear in GTEx, they are mainly healthy tissues.
  * Tissues not in GTEx but in IID: 
* Another reason to use IID is because I want to confirm
* **STEP #1: Graph IID 15 tissues**
* **STEP #2: Graph miR 15 tissues**
* **STEP #3: Graph into one**

graph 1            |  graph 2 | graph 3: iid pie
:-------------------------:|:-------------------------:|:-------------------------:
/ |  <img src="https://github.com/helen307/BCB330/blob/master/images/iid2.png" width="500" height="300" />  | <img src="https://github.com/helen307/BCB330/blob/master/images/label_iid_pie.png" width="500" height="300" />

# tissue-specific miR-gene - Combined
* Goal: use IID as reference. Need column 1 as miR, column 2 as gene, the rest of the columns are tissue names.

| miR | gene | tissue 1 | tissue 2 | tissue 3 | ... |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| hsa-let-7a | AAAA | 0 | 1 | ? | ... |
| hsa-let-7a | AAAA | 0 | 1 | ? | ... |

* **STEP #1: Query genes from mirDIP**
  * Need to keep track of which miR it is associated with. (modify the api to store this information)
* **STEP #2: Assignment**
  * "?" -> 10

| miR | gene | interaction | sum |
| ------------- | ------------- | ------------- | ------------- |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 2 |
| 0 | ? | 0 | 10 |
| ? | 0 | 0 | 10 |
| 1 | ? | ? | 11 |
| ? | 1 | ? | 11 |
| ? | ? | ? | 20 |

  * Post assignment: 
    * 0 or 1 or 10 -> 0
    * 2 -> 1
    * 11 or 20 -> "?"

* **STEP #3: Analyze Experimental miR-gene interaction**
  * Same as miR analysis

graph 1            |  graph 2 | graph 3: final pie
:-------------------------:|:-------------------------:|:-------------------------:
<img src="https://github.com/helen307/BCB330/blob/master/images/post-1.png" width="500" height="300" />  |  <img src="https://github.com/helen307/BCB330/blob/master/images/post-2.png" width="500" height="300" />  | <img src="https://github.com/helen307/BCB330/blob/master/images/post-pie.png" width="500" height="300" />
# All tables displayed by shiny app
* My local: http://127.0.0.1:5713
* Use the search bar to search for the miRNA, will select specific rows.
* Only 15 tissues, so no need to search for columns, already displayed.

# Major mistakes
* **Mistake 1**: when integrating with mirDIP, I just copy and pasted to the mirDIP table.
  * Why: misunderstood the whole process
  * How I fixed it: considered both expression in mirDIP and IID.
* **Mistake 2**: Data processing 
  * Agilent data: many mistakes. The main mistake was not having the right definitions.
  * Fixed
# Next step
* Final report - due Apr.15
* Organize all references - extract from my work journal
* Organize my code - clean up a bit
* Organize everything learned from this project into a html
# References