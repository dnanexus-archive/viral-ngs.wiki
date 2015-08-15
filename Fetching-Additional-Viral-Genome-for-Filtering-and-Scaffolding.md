*[This is a preview feature in development, some functionality and files mentioned may not be currently available, please stay tuned for updates]*

The assembly workflow has been pre-configured for assembly of the Ebola and Lassa viruses. If you are interested in assembly of other viruses besides these two, it is necessary to obtain the genomic fasta files of the viral species of interest. The `viral-ngs-fasta-fetcher` applet provides a simple way to download genomic files and format them in a way consistent with the pipeline.

To use this, open the [Broad Inst Viral NGS](https://platform.dnanexus.com/projects/BXx29vQ0y3FfPJv100237B88/data/utilities) project, and find the applet in the **utilities** folder.

[upcoming]

Click the **Copy** button to copy the applet into the project where you want to store the fetched genomic files, then switch over to that project.

[upcoming]

Click on the **viral-ngs-fasta-fetcher** applet name to launch the run dialogue.
![screen shot 2015-08-14 at 4 01 08 pm](https://cloud.githubusercontent.com/assets/13123683/9285773/6277414a-429e-11e5-8c4d-eba684e6736a.png)

Click on the small gear icon next to the applet name to see details of the applet and configure the input parameters.
![applet_gear](https://cloud.githubusercontent.com/assets/13123683/9286053/6f379206-42a1-11e5-91c2-f341089c849e.png)

In the configuration dialogue, fill in the the required parameters (red box). More details about the parameters are provided in the read-me on the left pane of the dialogue box (green box). Click save when you have filled in all the requisite parameters.

![configuration](https://cloud.githubusercontent.com/assets/13123683/9286201/c281dac8-42a3-11e5-93a8-d0d78cabef1d.png)

In the above example, we are fetching the 2 contigs of the lassa virus, which have NCBI accession numbers [NC_004296.1](http://www.ncbi.nlm.nih.gov/nuccore/23343509) and [NC_004297.1](http://www.ncbi.nlm.nih.gov/nuccore/23343512) respectively.

Once all the parameters are filled in, the applet should show that it is **runnable**.

You can modify the output directory where the fetched genomic fasta file will be stored.
![setoutput](https://cloud.githubusercontent.com/assets/13123683/9286147/faa170ae-42a2-11e5-8608-029013ab3b53.png)

Click on **Run as Analysis** to launch the fasta-fetcher applet.
![runanalysis](https://cloud.githubusercontent.com/assets/13123683/9286176/5f4e987e-42a3-11e5-96f8-c20bd6cf8a35.png)

You can monitor the progress of the applet in the **Monitor** tab of your project
![monitor](https://cloud.githubusercontent.com/assets/13123683/9286212/e9847a0e-42a3-11e5-94cf-96141f1e9d8f.png)

Once the job is **done**, the applet will produce 1 output file which contains the fetched genomic file in your chosen output directory. If multiple NCBI accession numbers were provided, the multiple fastas obtained will be concatenated to give a single output file.

In the viral-ngs pipeline, you should replace the **targets** input of the `filter` step and the **referece_genome** input of the `scaffold` step with the appropriate genomic files you have just fetched. You can follow the rest of the tutorial on the wiki [homepage](https://github.com/dnanexus/viral-ngs/wiki#run-the-workflow-and-monitor-its-progress).

![setinput](https://cloud.githubusercontent.com/assets/13123683/9286279/ef10e6aa-42a4-11e5-8f46-a12adb976a96.png)

*Advanced users:* Depending on your use case, the **targets** and **reference_genome** files may be different. Please refer to upstream documentation on the `filter` step [(see filter_lastal subcommand)](http://viral-ngs.readthedocs.org/en/latest/taxon_filter.html) and `scaffold` step [(see order_and_orient subcommand)](http://viral-ngs.readthedocs.org/en/latest/assembly.html)
