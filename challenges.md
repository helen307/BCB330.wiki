# Data preparation
1. The sample size are very small, do not know whether selected top 1% are biased?
2. The sample sizes are different across all the tissues, let the users to pick the threshold (%)? (this is the current method)
3. What to do when I have duplicates that have different SUM # in Expression tables? 
  * for now, exclude *, and averaged the sums for the replicates, and round to ceilling because I wanna test out the filtration part.
4. The mirDIP table also contains duplicates, they are the miRs that are found by different interactions. They vary a lot!
  * unique mirDIP table - add all up, found all 1...not sure if it is supposed to be like that
  * unique Expression table - DONE
  * find subset of mirDIP table
  * filter