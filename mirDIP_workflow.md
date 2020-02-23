# Time Management
* 2020-02-23
* Finish this part quickly, and consider how to filter
# General workflow
* Found ALL gene-gene interaction under specific tissues from IID;
1. Find unique genes in all the genes in step 1; (DONE in IID step as well)
2. Find the miRNAs that they interact within each tissue;
3. Use miRNA expression table to filter them out.
# Progress
* Copy pasted the API of mirDIP 4.1 into R
* There are examples to run
* It needs to be comma delimited STRING!
* How to convert the result into tab delimited file that can be saved?
  * `read.delim(sep="\t")`