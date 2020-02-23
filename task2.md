# Date
* 2020-02-23
# Task Description
* User specifies **a set of tissues**, return **ALL microRNA** that are expressed in the specified tissues.
# General workflow
* Redefine my table from pt 1 by users' choice of threshold - DONE
  * The table from pt 1 filtered out all the 0s, and everything else remained.
  * Filter out the microRNAs from mirDIP by new table that contains the SUM_USER
# Progress
* Go through each return miRNA from mirDIP, 
  * if the Mirna is in the new table, 
     * if the new table is 0
        * exclude the Mirna from mirDIP
     * else the new table is 1
        * write to : mirDIP filtered table
  * Therefore, we will have a mirDIP filtered table that contains verified microRNAs and a table that contains non-verified (that are not in the experiment)
* Get the two tables (not sure if the unverified list is important or not)
  * right now: only consider the verified list
  * But it is a little bit small????
* Successfully get them, move onto the next task.
  