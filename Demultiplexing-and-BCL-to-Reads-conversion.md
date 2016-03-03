**Contact: Yifei Men (ymen@dnanexus.com)**

The **Demultiplexing and BCL to Reads conversion** applet (hereforth referred to as *viral-ngs-demux*) is relevant to users who have raw BCL data from Illumina instruments and need to convert these binary files to demultiplexed read files compatible to various downstream viral-ngs pipelines.

To find the DNAnexus applet ID associated with the latest release of the *viral-ngs-demux* tool, perform the following command on the command line in a unix environment with dx-toolkit installed:

`dx find data --class applet --path project-BXx29vQ0y3FfPJv100237B88:/utilities --name viral-ngs-demux --brief | cut -f2 -d ':'`

## Required Files
This applet expects the RUN directory from Illumina instruments to be uploaded onto the DNAnexus platform using the DNAnexus `incremental-upload` tool. For an example of setting up `incremental-upload` through Ansible, please refer to the `dx-streaming-upload` role ([github repo](https://github.com/dnanexus-rnd/dx-streaming-upload)). Please refer to the [documentation](https://github.com/dnanexus-rnd/dx-streaming-upload#role-variables) of `dx-streaming-upload` on suggestions to automatically launch this applet upon successful upload of a RUN. An alternative version of this module which support `tar` files that can be decompressed to reconstitute the RUN directory is forthcoming.

Optionally, a user-defined SampleSheet can be provided. This SampleSheet file should be a tab-limited or comma-separated file with header and four named columns: barcode_name, library_name, barcode_sequence_1, barcode_sequence_2. Providing an external SampleSheet will override the existing SampleSheet found in the the RUN folder. If an external SampleSheet is not provided by user, the default behavior is to look for a SampleSheet.csv in the root of the RUN directory.

## Output files

This applet outputs a series of demultiplexed unmapped bam files (1 for each sample as specified in the SampleSheet), as well as a metric file for QC purposes.

## Running the demux applet

To use this applet, open the [Broad Inst Viral NGS](https://platform.dnanexus.com/projects/BXx29vQ0y3FfPJv100237B88/data/utilities) project, and find the applet in the **utilities** folder.

Click the **Copy** button to copy the applet into the project where your uploaded RUN directory can be found, then switch over to that project.

Click on the **viral-ngs-demux** applet name to launch the run dialogue.
![Run_Dialogue](https://cloud.githubusercontent.com/assets/13123683/13298949/b577a730-daed-11e5-82d1-ac0d61c8da3d.png)

Find the `incremental_upload_sentinel` record that corresponds to the RUN folder that you want to demultiplex. The sentinel record from `incremental upload` will be named in the form `run.<run-id>.lane.all.upload_sentinel`.
![Find Incremental Upload Sentinel Record](https://cloud.githubusercontent.com/assets/13123683/13301210/afa762fe-daf8-11e5-9ddb-692fb1f54a65.png)

Click on the small gear icon next to the applet name to see details of the applet and configure the input parameters. All required input has been pre-populated with default values for your convenience.
![gear icon](https://cloud.githubusercontent.com/assets/13123683/13301239/d0b736c2-daf8-11e5-9dbd-970eea3fa726.png)

Please refer to the README document on the left of the dialogue for more explanations on the parameters and sample values. *(Note: If you're using a machine rather than a single-lane instrument (such as MiSeq), you may need to specify the correct lane against which demultiplexing should be run.)*
![info dialogue](https://cloud.githubusercontent.com/assets/13123683/13301249/e0c8d73c-daf8-11e5-9fa3-d9ba549eeb95.png)

Once all the required parameters are filled in, the applet should show that it is **runnable**.
![runnable job](https://cloud.githubusercontent.com/assets/13123683/13301257/f105cf06-daf8-11e5-8efa-e0c2ec564c3a.png)

Optionally, you may choose the output folder in which to store the generated unmapped read files.

Finally, click **Run Analysis** to begin the demultiplexing job.

You can monitor the progress of the job in the **Monitor** tab of the project.
![monitor job](https://cloud.githubusercontent.com/assets/13123683/13301290/0cbf6f4a-daf9-11e5-845f-d5adfa1bba2f.png)

## Reference Materials
For advanced options for this demultiplexing module, please consult the [upstream documentation from viral-ngs](http://viral-ngs.readthedocs.org/en/latest/illumina.html?highlight=demultiplex)

The demux module makes use of the Picard tool suite, and more information can be found [here](https://broadinstitute.github.io/picard/command-line-overview.html)