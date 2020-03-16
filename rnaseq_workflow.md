# Download data
* Log into cluster `ssh helen307@ijcluster.uhnres.utoronto.ca`
* Download data (extremely large files)
* One option is to use [wget](https://www.jianshu.com/p/f37a9a87d463)
* Prefer using [prefetch](http://www.metagenomics.wiki/tools/short-read/ncbi-sra-file-format) and convert sra file to fastq
* Check if they are [pair-ends or single-end](https://www.jianshu.com/p/3fa77c52e507): `fastq-dump -X 1 --split-spot -Z SRR5489805.sra | wc -l`. 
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
* On local, download from remote the html file with this command: `scp helen307@ijcluster.uhnres.utoronto.ca:result/SRR649944_1_fastqc.html /Users/helending/Downloads `
* Cut and trim by [cutadapt]
* After trimming and cutting, do the quality report again to see if it is satisfied
# Analyzing FastQC report