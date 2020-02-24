# Date
* 2020-02-22
# General Purpose
* Update mirDIP
  1. User specify **confidence level**, return **all interactions** that are under that confidence level
    * mirDIP contains this feature
  2. User select **tissues**, return **all miRNA** under that tissue
  3. User specify **miRNAs**, return **all tissues** in which miRNAs are expression
  4. User select a **set of tissues + miRNAs**, return **expression information**
# Notes
1. Big picture
  * The miRNAs in each tissue that I found is _experimental_
  * The miRNAs found by mirDIP is _theoretical_
2. User select **tissues**, return **all miRNA** under that tissue
  * **KEY IDEA**: Filter the resulting microRNAs in the mirDIP result and write the ones that express to a table.
  * **Challenge**: I could not define a 0/1 for each miRNA in table 1 because there is no standard threshold for it. My potential solution would be to write a function that takes in 1:5 (eg. the series contains 5 samples), and SUM column = 1/2/3/4/5 and add a column to that table_copy to be 0/1 depending on the user's choice. 
  * After I am able to define each microRNA, I would go through the list of returned microRNA and see if there is a "0" in table 1 added column: SUM_USER. If it is "1", then write them to a table. Result: that table contains all the microRNAs that are verified. Therefore, if they select the tissue, all the microRNAs would be returned.
## known miR
3. Every time the user select their threshold, and we generate a new pt 1 table for each of the sample they specify. Go through the mirDIP table one by one and filter them out.
## novel miR

| tissue 1 | tissue 2 | tissue 3 | tissue 4 | ... |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| verified miRNA1  | verified miRNA10| | | |
| verified miRNA2  | verified miRNA11| | | |
| verified miRNA3  | verified miRNA12| | | |
| ... | | | | |

3. User specify **miRNAs**, return **all tissues** in which miRNAs are expression
  * **KEY IDEA**: should I keep track of another table that contains all the microRNAs and in another column, store all the tissues they are in. (o.w. will be a long search time?)

| miRNA | tissues |
| ------------- | ------------- |
| verified miRNA1  | tissue 1, tissue 2, tissue 3|
| verified miRNA2  | tissue 2, tissue 4|
| ... | |

4. User select a **set of tissues + set of miRNAs**, return **expression information**
  * **KEY IDEA**: this is a smaller set of the problem in both task 2 and 3.
  * come back and solve this after solving task 2 and 3!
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
| miR 1 | 0 | 1 | ? | |
| miR 2 | 1 | ? | | |
| miR 3 | | | | |
| ... | | | | |

4. Use step 1 to filter out microRNA in step 3