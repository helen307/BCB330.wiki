# General idea
* Tissue "specificity" or generality with each miR and gene
* Are miRs normally distributed, or there is a skew that some are more tissue specific (what percent per tissue), etc.
* Goal: list of tissue where we have info on both miR and gene (use this info to filter mirDIP searches)

# My steps
1. Find all expression data (miRNA-seq)
2. Integrate all tissue tables (the function is written already)
3. Find miR and gene distribution
  * **General statistics**: Are miRs and genes normally distributed? Density plot, x-axis is different tissues.
  * **For each**: Whether some are more tissue specific? How many tissues an miR is associated with? record a number for each miR. Plot the number.
5. Produce a list of tissues that have info on both miR and gene
6. (Use this table to filter out mirDIP)

# Clarification
* The way that I filter out mirDIP was not okay (I just copied and pasted experimental data into mirDIP table, I can not do it.)