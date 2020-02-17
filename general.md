# General workflow
* select only the normal samples
* read agilent files 
* Remove the bright and dark corner positive controls
* plot density before background correction and normalization
* background correction, plotdensities
* normalization: quantile method, plotdensities
* define expression threshold
  * Select the top 1%, have a function ("nlargest") to select those
  * inspect # of times data is selected from each sample
  * **see if they are biased!**