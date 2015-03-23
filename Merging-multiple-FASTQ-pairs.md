The assembly workflow typically takes one pair of FASTQ files as input. If you have multiple pairs of FASTQ files from different sequencing runs of the same sample, the workflow can not use those directly. However, the workflow can alternatively take as input a so-called "unmapped" BAM file, which can hold combined runs as *read groups* within the BAM. A utility called **fastqs_to_bam** is available to merge multiple pairs of FASTQ files into such an unmapped BAM file.

To use this, open the [Broad Inst Viral NGS](https://platform.dnanexus.com/projects/BXx29vQ0y3FfPJv100237B88/data/utilities) project, and find the applet in the **utilities** folder.

![](https://dnanexus.github.io/viral-ngs/wiki/fastqs_to_bam/0100_copyapplet.png)

Click the **Copy** button to copy the applet into the project with all your FASTQ files, then switch over to that project.

![](https://dnanexus.github.io/viral-ngs/wiki/fastqs_to_bam/0200_clickapplet.png)

Click on the **fastqs_to_bam** applet name to get it ready to run.

![](https://dnanexus.github.io/viral-ngs/wiki/fastqs_to_bam/0300_runapplet.png)



