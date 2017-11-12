# CSHL SEQTEC 2017 Transcriptome Assembly

In this workshop, we will be performing both genome-guided and genome-free transcript reconstruction.

For genome-guided reconstruction, we will leverage the [Tuxedo2](https://www.nature.com/articles/nprot.2016.095) protocol, leveraging [HISAT2](https://ccb.jhu.edu/software/hisat2/index.shtml) tool for aligning RNA-Seq reads to a target genome, and [StringTie](https://ccb.jhu.edu/software/stringtie/) for reconstructing transcript isoforms.

We will also leverage [Trinity](http://trinityrnaseq.github.io) for genome-free transcript reconstruction, and compare our de novo assembled transcripts to the genome-guided reconstructions by aligning our Trinity transcripts to the target genome using [GMAP](http://research-pub.gene.com/gmap/) and visualizing all the data using [IGV](http://software.broadinstitute.org/software/igv/).

## Target genome and RNA-Seq data

Our genome and RNA-Seq data can be found at:

    %   ls ~/workspace/data/trinity/rnaseq/*

.

    /home/ubuntu/workspace/data/trinity/rnaseq/minigenome.fa   
    /home/ubuntu/workspace/data/trinity/rnaseq/samples.txt
    /home/ubuntu/workspace/data/trinity/rnaseq/minigenome.gtf
    
    /home/ubuntu/workspace/data/trinity/rnaseq/data:
    sA_rep1_1.fastq.gz  sA_rep2_2.fastq.gz  sB_rep1_1.fastq.gz  sB_rep2_2.fastq.gz
    sA_rep1_2.fastq.gz  sA_rep3_1.fastq.gz  sB_rep1_2.fastq.gz  sB_rep3_1.fastq.gz
    sA_rep2_1.fastq.gz  sA_rep3_2.fastq.gz  sB_rep2_1.fastq.gz  sB_rep3_2.fastq.gz


The genome data correspond to a small subset of the Drosophila genome (~200 genes) and the RNA-Seq data correspond to two conditions (sA & sB), with each containing three biological replicates (rep1,2,3).  

The minigenome.gtf contains the reference transcript structure annotations, and the 'samples.txt' file describes the relationships between samples, replicates, and their corresponding paired-end RNA-Seq fastq files.

## Setting up your local workspace

Create a 'transreco' directory in your workspace where you will perform your analyses.

    %  cd ~/workspace
    %  mkdir transreco
    %  cd transreco

Copy over the genome and rna-seq data to your current working directory 'transreco'.

    %  cp -r ~/workspace/data/trinity/rnaseq/* .

## View the genome and annotations using IGV

Load the 'minigenome.fa' into IGV as a new genome, and then load in the annotations 'minigenome.gtf'. Setting the annotations to 'squished' will enable you to see all the different reference isoforms for each gene.

<img src="images/minigenome_IGV.png" >


