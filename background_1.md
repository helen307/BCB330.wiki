# Time Management
* Date: 2020-01-10
* Start: 10:15
* End: --:--
* Time Used: --min
# Objectives
* Different experiments for expression data
* Method for each experiments
# Progress
*
# Conclusion and Outlook
* Next step: Normalization methods for microarray
# Notes
## METHODS
1. Microarray
* Set up: A glass slide like surface with rows and columns. Each spot in the array contains ssDNA that corresponds to a single gene. 
* Experiment: (example) Healthy tissue sample --> healthy cDNA labeled green. Tumour tissue sample --> cancerous cDNA labeled red. Mix the two tyes of cDNA, hybridized to microarray. Each spot will show a colour: either green/red/yellow. 
* Result: 
  * Green: the gene in the spot is strongly repressed in cancer cells
  * Red: the gene is strongly expressed in cancer cells
  * Yellow: neither strongly expressed or strongly repressed in cancer cells.
  * [ref](https://www.pbs.org/wgbh/nova/teachers/activities/3413_genes_02.html)
* Disadvantage: the number of gene tested depends on the number of spots you have. Hard to investigate the change of mRNA
2. RNA-seq
* Experiment: mRNA --> cDNA --> sequence cDNA --> compare the gene sets
* Repetition: estimate the differentiation of RNA-seq.
  * Two gene sets are _different_ if the change between the group is greater than the change within the group. 
* Expression of the same gene in different cells agrees with **log-normal** which was proved by PCR.
* Result: 
  * Raw read counts agrees with the **Poisson Distribution**.
  * If the same sample has different results in 2 experiment, it is called **shot noise**. The variation in RNA-seq repetition becomes **Poisson noise**.
3. Difference! Microarray & RNA-seq
* RNA-seq: creates **discrete counts** [0 / 1]. The total number is static which means if the gene expression is high, then it will cover a high percentage in sampling.
* Microarray: detects the **intensity of fluorescent signal** [continuous].
4. Databases
* [GEO](https://www.ncbi.nlm.nih.gov/geo/)
* [EBI](http://www.ebi.ac.uk/arrayexpress/)
5. Differential expression (DE)
* Fold change Calculation
  * `E = mean(group1)`
  * `B = mean(group2)`
  * `FC = (E - B) / min(E, B)`
  * Choose 2-3 times of gene to be the result. 
  * Disadvantage: for genes with low expression, 3 can be a noise factor. For genes with high expression, 1.1 can be too much. Also, not taking into account the difference within the group, therefore it does not contain any statistical meaning.
* Statistics
  * h0: Same expression level under different process.
  * t-test
  * ANOVA
* Fold change + statistical calculation
# References
* Notes drawn from (https://blog.csdn.net/weixin_33852020/article/details/89620497)