# General workflow
1. A list of all the platforms
2. Choose the best normalization method (eg.  miRNA-seq -> edgeR; affymetrix -> affy; Agilent -> LIMMA)
  * Some are already normalized?
3. "Threshold" expression to decide if a microRNA is expressed (1) or not expressed (0) in one tissue.
  * Threshold: 
4. Separate known and novel microRNAs if the datasets contain both
  * Get human miRNAs from each series
5. Merge into one table

# Read, select, define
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
# TEST
* fixed in GSE45666