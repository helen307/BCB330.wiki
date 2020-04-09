Progress
* Lost all my files due to the inappropriate commit command
* Solution: 
  * `git reflog` : to see all the commits, record the id of the previous commit you want to revert to
  * `git revert <commit_id>`
  * `git reset --soft HEAD@{1}` : move pointer to the previous commit
  * `git commit -m "Revert to 5e198ab"` : commit the revert
* All the files came back to my local directory