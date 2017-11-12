# CSHL SEQTEC 2017 Transcriptome Assembly

In this workshop, we will be performing both genome-guided and genome-free transcript reconstruction.

For genome-guided reconstruction, we will leverage the [Tuxedo2](https://www.nature.com/articles/nprot.2016.095) protocol, leveraging [HISAT2](https://ccb.jhu.edu/software/hisat2/index.shtml) tool for aligning RNA-Seq reads to a target genome, and [StringTie](https://ccb.jhu.edu/software/stringtie/) for reconstructing transcript isoforms.

We will also leverage [Trinity](http://trinityrnaseq.github.io) for genome-free transcript reconstruction, and compare our de novo assembled transcripts to the genome-guided reconstructions by aligning our Trinity transcripts to the target genome using [GMAP](http://research-pub.gene.com/gmap/) and visualizing all the data using [IGV](http://software.broadinstitute.org/software/igv/).


