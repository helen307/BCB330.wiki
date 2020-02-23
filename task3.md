# Date
* 2020-02-23
# Task
* User provide miRNA, return all tissues they are in.
# General workflow
1. create a large table that contains all verified micrornas
  * 1: verified
  * 0: verified to be excluded
  * ?: unverified

| miR | tissue 1 | tissue 2 | tissue 3 |
| ------------- | ------------- | ------------- | ------------- |
| miR 1  | 1 | 1 | 0 |
| miR 2  | ? | 1 | ? |
| miR 3  | 1 | 0 | 0 |
| ... | | | |
2. write a function that takes in a set of microRNA and return the set of tissues they appear.
* They should be returned according to each microRNA, sample output as following:

| miR | tissue |
| ------------- | ------------- | 
| user miR 1  | tissue1, tissue2, tissue4 |
| user miR 2  | ? | 
| user miR 3  | tissue1, tissue5| 
| ... | | | |

# Progress
* Go back and create such table in the last task, TASK2
* How to find the tissues?
  * Potential solution: look at the table in task 2, find that microRNA, and store everything in that row that has a "1"