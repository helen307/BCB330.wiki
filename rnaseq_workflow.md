# Download data
* Log into cluster `ssh helen307@ijcluster.uhnres.utoronto.ca`
* One option is to use [wget](https://www.jianshu.com/p/f37a9a87d463)
* The other option (Preferred) is [prefetch](http://www.metagenomics.wiki/tools/short-read/ncbi-sra-file-format) and convert sra file to fastq
* Check if they are [pair-ends or single-end](https://www.jianshu.com/p/3fa77c52e507): `fastq-dump -X 1 --split-spot -Z SRR5489805.sra | wc -l`. 
  * cannot find command - Fastq-dump? `export PATH=/home/helen307/sratoolkit.2.10.4-centos_linux64/bin/:$PATH
`
  * Pair returns 8 and single returns 4
  * Separate files accordingly: 
     * If 8: `--split-3` does not work, try `--split-files`
     * If 4: `fastq-dump  SRR5489805.sra`
* Get .fastq file in pwd
# Process data
* [quality report](https://www.jianshu.com/p/3fa77c52e507)
  * Actually no need to use `nohup` it only allow to run even if I disconnect from cluster
  * `nohup /home/helen307/FastQC/fastqc -o /home/helen307/result -t 6 ./SRR649944_1.fastq &`
  * Run `tail -f nohup.out` on another terminal to check if the report has finished running
* [quality - graphics explained](https://zhuanlan.zhihu.com/p/20731723)
* On **local**, download from remote the html file with this command: `scp helen307@ijcluster.uhnres.utoronto.ca:result/SRR649944_1_fastqc.html /Users/helending/Downloads `
* Cut and trim by [cutadapt]
  * Not necessary for miRNA-seq
* After trimming and cutting, do the quality report again to see if it is satisfied
# Analyzing FastQC report
## Basic Satistics
## Per base sequence quality
* x-axis: 1-30 position
* y-axis: quality score - Q = -10*log10（error P）which means that 20 represents 1% error rate, 30 represents 0.1% error rate
* Each box-plot represents all sequencing on that position. Top bar: 90%, bottom bar: 10%, middle: 50%, top box: 75%, bottom box: 25%
* Blue line: average on each position
* Requirement: 10% > 20 , which means Q20 filtration. 20 and below is shown in red.
## Per sequence quality scores
* x-axis: Q value
* y-axis: reads of each Q value
* Requirement: peak at around 40
## Per base sequence content
* It determines what to chop off
## Per sequence GC content
* Blue line: distribution from experience
* Red line: real value
* Requirement: if the two lines are close
## Per base N content
## Sequence Length Distribution
* Requirement: if the sequence length are very different, it means the data is not reliable
## Sequence Duplication Levels
## Overrepresented sequences
## Adapter Content
* Shows the adapter on the two ends of the sequence
* Requirement: all lines stay at x=0.
* If it doesn't meet the requirement, cut them