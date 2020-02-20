# Date
* 2020-02-20
# Background Correction: LIMMA package
* Default: subtract the background intensity from the fore-ground intensity for each spot. If the RGList object has not already been background corrected, then normalizeWithinArrays will do this by default.
* The following are equivalent
  * `MA <- normalizeWithinArrays(RG)`
  * `RGb <- backgroundCorrect(RG, method="subtract")`
  * `MA <- normalizeWithinArrays(RGb)`
* To identify DE
  * `RG <- backgroundCorrect(RG, method="normexp", offset=50)`
  * This method adjusts the foreground adaptively for the background intensities and results in strictly positive adjusted intensities, i.e., negative or zero corrected intensities are avoided. The use of an offset damps the variation of the log-ratios for very low intensities spots towards zero.
# Progress
* Understood why my approach of using "normexp" did not yield the correct answer: I chose all the normal files, so there should not be any DE, which is what "normexp" dedicates in doing
* I should delete the optional parameter and try again plotting the density plots.
# Normalization Between Arrays
* Notice that it is important to know how background correction was handled.  Avoid missing values in log-ratios which might arise from negative or zero corrected intensities
  * suggested: `RG.b <- backgroundCorrect(RG,method="minimum")`
# Reference
Chapter 6 from: https://bioconductor.org/packages/release/bioc/vignettes/limma/inst/doc/usersguide.pdf