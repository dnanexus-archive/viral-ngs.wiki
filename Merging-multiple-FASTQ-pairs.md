The assembly workflow typically takes one pair of FASTQ files as input. If you have multiple pairs of FASTQ files from different sequencing runs of the same sample, the workflow can not use those directly. However, the workflow can alternatively take as input a so-called "unmapped" BAM file, which can hold combined runs as *read groups* within the BAM. A utility called **fastqs_to_bam** is available to merge multiple pairs of FASTQ files into such an unmapped BAM file.

To use this, open the [Broad Inst Viral NGS](https://platform.dnanexus.com/projects/BXx29vQ0y3FfPJv100237B88/data/utilities) project, and find the applet in the **utilities** folder.

![](https://dnanexus.github.io/viral-ngs/wiki/fastqs_to_bam/0100_copyapplet.png)

Click the **Copy** button to copy the applet into the project with all your FASTQ files, then switch over to that project.

![](https://dnanexus.github.io/viral-ngs/wiki/fastqs_to_bam/0200_clickapplet.png)

Click on the **fastqs_to_bam** applet name to get it ready to run.

![](https://dnanexus.github.io/viral-ngs/wiki/fastqs_to_bam/0300_runapplet.png)

Click the **fastq1** input. In the selection dialog that appears, use the checkboxes to select all the FASTQ files corresponding to the "left" mate reads of your sequencing runs. 

![](https://dnanexus.github.io/viral-ngs/wiki/fastqs_to_bam/0400_fastq1.png)

The order of these files will be important. Click on the "*n* items selected" subheading and verify the order; drag-and-drop to rearrange as needed.

![](https://dnanexus.github.io/viral-ngs/wiki/fastqs_to_bam/0500_fastq1order.png)

Save these inputs and switch to the **fastq2** input, then select the FASTQ files corresponding to the "right" mate reads of your sequencing runs.

![](https://dnanexus.github.io/viral-ngs/wiki/fastqs_to_bam/0600_fastq2.png)

Also verify or correct the order of these files, which **must match** the order of the **fastq1** files.

![](https://dnanexus.github.io/viral-ngs/wiki/fastqs_to_bam/0700_fastq2order.png)

Save these inputs to return to the Run dialog. Click on the gear icon to configure additional fastq_to_bam settings.

![](https://dnanexus.github.io/viral-ngs/wiki/fastqs_to_bam/0800_filled.png)

Enter a descriptive sample name (don't use spaces or special characters), and set **one_sample** to True. Then click Save to return to the Run dialog.

![](https://dnanexus.github.io/viral-ngs/wiki/fastqs_to_bam/0850_samplename.png)

When ready, click **Run Analysis**.

When the **fastqs_to_bam** job finishes, it will output the merged BAM file into your project, which you can then use as the input to the assembly workflow according to the [main instructions](https://github.com/dnanexus/viral-ngs/wiki/Home).

If you provide an unmapped BAM file to the assembly workflow, leave the **paired_fastq** input empty.

![](https://dnanexus.github.io/viral-ngs/wiki/0800_analysisdialog.png)

### Splicing fastqs_to_bam into the workflow

If you plan on numerous analyses with pooled runs, it's possible to splice the **fastqs_to_bam** step into the main workflow, so that the whole process runs unattended. To do this, find the assembly workflow in your project, and click **Edit**

![](https://dnanexus.github.io/viral-ngs/wiki/fastqs_to_bam/0900_editworkflow.png)

Here you can add the **fastqs_to_bam** stage, move it to the beginning, and drag its output to the input of the **deplete** stage. Here's what it should look like:

![](https://dnanexus.github.io/viral-ngs/wiki/fastqs_to_bam/1000_editedworkflow.png)

Don't forget to set **one_sample** to True in the fastqs_to_bam stage configuration.