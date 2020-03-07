# Date: 2020-02-22
* GSE28954 is the only one that is fixed!
* 2020-02-23: have done most of the planning. Do all the normal tissues ASAP to continue the testing afterwards.
  * also, after finished the normal tissue expression tables, figure out the "a" (a proper way to store it!)
* Before presentation 3/2, should be done before task 4 at least.
* Try to plan the api part better, write a function to separate each tissue
* 2020-02-24: done with the miRNA-tissue table from mirDIP
* next step:
  * find unique ones - DONE
  * filter by table 1 - DONE
* mirDIP is down, tried the original api, doesn't work
* 2020-03-05: included all the data Igor sent to me, will process the novel data from the datasets I processed previously. And also plan for tomorrow: figure out how to integrate with [GTEX](https://gtexportal.org/home/).
* 2020-03-06: clean and mapped identifier of GTEX. I find that I need to keep track of the genes of the target miR when retrieving these, so that I could know the targeted genes, and find their coverage in gtex file. I will do this tomorrow and try to analyze for existing data. Then find more normal data on gtex to verify my findings. In the end find disease data and compare.