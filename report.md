My complete workflow
# STEP 1: processing GEO data 
* A list of **normal** data can be found [here](https://github.com/helen307/BCB330/wiki/list)
## Agilent data
* An [example](https://htmlpreview.github.io/?https://github.com/helen307/BCB330/blob/master/GSE28283.nb.html) on heart retrieved from GEO: [GSE28954](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE28954)
1. **Download data from EBI**
* It has a SDRF file which is easy to identify the normal and disease samples.
2. **Select normal samples**
3. **Read Agilent files**
* `limma::read.maimages`
4. **Inspect data**
* Decide whether I should pick NegativeControl alone or NegativeControl + non-human miR by plotting them vs the rest.
* All the samples seem to show that we need to pick only the NegativeControl
* This may indicate that they are not good data (?)
* This can also inspect whether the data is normalized or not (I can also check it on the link to GSM, there are always information about how they are normalized)
* Most of the normalization method is quantile, some use 90% by GeneSpring.
5. **Find human miR**
6. **Remove Bright and Dark corners**
7. **Define expression threshold**
* Find the n largest values (top 1%) and their positions to make sure that the selected largest numbers are not biased selections, i.e. they are not chosen from the same sample.
* The lowest of the largest n is the threshold
8. **Define the expression of each miRNA in each sample**
* Assign 0 if the human miR's expressivity is less than the threshold.
* Assign 1 otherwise.
9. **Let users decide how many samples are expressed**
* Due to the various sample numbers, there is no threshold.
* User can define the percentage
10. **Check duplication**
* Many miR are duplicated, so I integrated them into one by averaging their sum and record their repeated times. 
11. **Confirmed that all non-human and NegativeControl gets a 0**
12. **Save known and novel separately**
## miRNA-seq data
# STEP 2: Build tissue-specific miRNA catalogue
1. **Download human PPI from IID**
* [Link](http://iid.ophid.utoronto.ca)
2. **Query the associated miRNA of the genes in IID by mirDIP 4.1**
* Used the [API from mirDIP 4.1]((http://ophid.utoronto.ca/mirDIP/))
* With different confidence levels: "Very High", "High", "Low", "Very Low"
3. **Combine all my expression tables into *expression table***
* Into a big table with unique miR from all tissues
4. **Filter the mirDIP table with my expression table**
* Assign "?" if in mirDIP table but not in expression table
* Otherwise, copy and paste the value in expression table
# STEP 3: Verify my System by comparing to GTEX data
* [GTEX](https://gtexportal.org/home/) contains tissue-specific gene expressions.
1. **Store the relationship between gene and miRNA when querying from mirDIP**
* Stored using `hash()`
2. **Inspect the gene expression in the keys in GTEX**
3. **Inspect the miR expression in the values in my system**
4. **Compare these**
* How many tissues under which the gene is expressed vs. How many tissues under which the miR is expressed?
# My files
## `mirDIP_filter_task.Rmd`
### `API.R`
### `mirDIP_filter_task_helper.R`
### `tasks_helper.R`
## `gtex.Rmd`
## `code` folder
* All processed dataset: contains normal and diseased from GEO + literature
# Clean expressivity data
Platform: Agilent

GEO series: GES28423

Number of novel miR: 0

Number of known miR: 3224

Novel miR file: /

Known miR file: final_known_no_ast_GSE28423.csv