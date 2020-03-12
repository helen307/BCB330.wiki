# General idea
* Tissue "specificity" or generality with each miR and gene
* Are miRs normally distributed, or there is a skew that some are more tissue specific (what percent per tissue), etc.
* Goal: list of tissue where we have info on both miR and gene (use this info to filter mirDIP searches)

# My steps
1. Find all expression data (miRNA-seq)
2. Integrate all tissue tables (the function is written already)
3. Find miR distribution
  * Are miRs normally distributed?
4. Find gene distribution
  * Are genes normally distributed?
5. Produce a list of tissues that have info on both miR and gene
6. (Use this table to filter out mirDIP)

# Clarification
* The way that I filter out mirDIP was not okay (I just copied and pasted experimental data into mirDIP table, I can not do it.)