# Date
* 2020-02-22
# General Purpose
* Update mirDIP
  * User specify confidence level, return all interactions that are under that confidence level
    * mirDIP contains this feature
  * User select tissues, return all microRNA under that tissue
  * User specify miRNAs, return all tissues in which miRNAs are expression
  * User select a set of tissues, return information of the expression of the user-specified miRNAs.
  * (both normal and disease-related tissue should be considered)
# Notes
* Big picture
  * The miRNAs in each tissue that I found is _experimental_
  * The miRNAs found by mirDIP is _theoretical_
    * It is collected across 30 different sources
  * Therefore my job is to define the miRNA by mirDIP: which tissue is it in? By adding experimental data onto it.
# General workflow
1. Make a big table of miRNA-tissue

| | tissue 1 | tissue 2 | tissue 3 | tissue 4 | ... |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| miR 1 | 0/1| | | | |
| miR 2 | | | | | |
| miR 3 | | | | | |
| miR 4 | | | | | |
| ... | | | | | |

2. Use [IID](http://iid.ophid.utoronto.ca) to find gene-gene interactions under each tissue, and create a table like:
* IID: search gene-gene interactions with tissue specificity (normal + disease)

| tissue 1 | tissue 2 | tissue 3 | tissue 4 | ... |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| gene1-gene2 | gene3-gene4| | | |
| gene4-gene5 | gene5-gene6| | | |
| ... | | | | |

3. Use [mirDIP 4.1](http://ophid.utoronto.ca/mirDIP/) to search for the miRNAs that are associated with each each in step 2's table, and create a table like. Classify if the miRNA-gene interaction in mirDIP under tissues.
* mirDIP: search miRNA-gene interaction, contains __confidence level__ option

| tissue 1 | tissue 2 | tissue 3 | tissue 4 | ... |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| associated miRNA in table 2 | | | | |
| ... | | | | |

4. Use step 1 to filter out microRNA in step 3