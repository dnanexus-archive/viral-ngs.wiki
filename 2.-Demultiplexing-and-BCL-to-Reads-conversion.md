**Contact: Yifei Men (ymen@dnanexus.com)**

The **Demultiplexing and BCL to Reads conversion** workflow (henceforth referred to as *viral-ngs-demux-only*) is relevant to users who have raw BCL data from Illumina instruments and need to convert these binary files to demultiplexed read files compatible to various downstream pipelines (including viral-ngs assembly and viral-ngs metagenomics). This workflow also executes basic QC analysis using [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) and alignment hit count against a list of provided sequences.

To find the DNAnexus workflow ID associated with the latest release of the *viral-ngs-demux-only* workflow, perform the following command on the command line in a Unix environment with dx-toolkit installed:

`dx find data --class workflow --path project-BXx29vQ0y3FfPJv100237B88:/utilities --name viral-ngs-demux-only --brief | cut -f2 -d ':'`

## Required Files
This applet performs best when the RUN directory from Illumina instruments is uploaded onto the DNAnexus platform using the DNAnexus `incremental-upload` tool. For an example of setting up `incremental-upload` through Ansible, please refer to the `dx-streaming-upload` role ([github repo](https://github.com/dnanexus-rnd/dx-streaming-upload)). Please refer to the accompanying [documentation](https://github.com/dnanexus-rnd/dx-streaming-upload#role-variables) of `dx-streaming-upload` on suggestions to automatically launch this workflow upon successful upload of a Illumina run. 

Alternatively, this module supports, as input, an array of input `tar` files that can be decompressed to reconstitute the RUN directory. It is the user's onus to ensure that the array of input `tar` files reconstitute the RUN directory fully and completely. Note that the inputs `upload_sentinel_record` or `run_tarballs` are naturally mutually exclusive.

Optionally, a user-defined `SampleSheet` can be provided. This `SampleSheet` file should be a tab-limited or comma-separated file with header and four named columns: `barcode_name`, `library_name`, `barcode_sequence_1`, `barcode_sequence_2`. Providing an external `SampleSheet` will override the existing `SampleSheet` found in the RUN folder. If an external `SampleSheet` is not provided by user, the default behavior is to look for a `SampleSheet.csv` file in the root of the RUN directory.

## Sequencing Machines Supported

The workflow have been set up to dynamically allocate computing resources to optimize demultiplexing across multiple Illumina machines (including, but restricted to *MiSeq*, *NextSeq* and *HiSeq*). For larger Illumina machine (e.g. **NextSeq** or **HiSeq**) with more than 1 sequencing lanes, the applet will automatically detect the number of lanes in the RUN, and demux on all lanes sequentially, unless otherwise specified in the `lanes` parameter.
 
## Output files

This applet outputs a series of demultiplexed unmapped bam files (1 for each sample as specified in the `SampleSheet`), as well as a metric file for QC purposes.

When the option **Output samples in subfolders** (corresponding to `per_sample_output` parameter) is set to **True**, subfolder will be created for each demultiplexed sample (according to specification in `SampleSheet`). Per-sample QC metrics (such as FastQC reports and hit counts) will be stored in sample-subfolders, while per-run QC metrics (such as counts of barcodes and demux metrics) will be stored in the root folder.

## Running the demux workflow

To use this workflow, open the [Broad Inst Viral NGS](https://platform.dnanexus.com/projects/BXx29vQ0y3FfPJv100237B88/data/utilities) project, and find the `viral-ngs-demux-only` workflow in the **utilities** folder.

Click the **Copy** button to copy the applet into the project where your uploaded RUN directory can be found, then switch over to that project.

Click on the **viral-ngs-demux** workflow name to launch the run dialogue.

![Run Dialogue](https://cloud.githubusercontent.com/assets/13123683/16741672/3e0b93c2-4759-11e6-8ca8-a0365cfcfa40.png)

Find the `incremental_upload_sentinel` record that corresponds to the RUN folder that you want to demultiplex. The sentinel record from `incremental upload` will be named in the form `run.<run-id>.lane.all.upload_sentinel`.
Alternatively, select an array of `tar` files that reconstitute the RUN directory when decompressed.

![Chained sentinel record](https://cloud.githubusercontent.com/assets/13123683/16741733/85837a80-4759-11e6-965a-3e6f3a45019d.png)

Click on the small gear icon next to the applet name to see details of the applet and configure the input parameters. All required input has been pre-populated with default values for your convenience.

*Note: if the RUN is from a HiSeq machine, and the RUN folder is provided as `tar` files not a `upload_sentinel_record`, please toggle the* **Run is from a HiSeq machine** *option to* **True**.

![Demux configurations](https://cloud.githubusercontent.com/assets/13123683/16741765/a17c7070-4759-11e6-86a3-20c5d59dda50.png)

Optionally, you may choose the output folder in which to store the generated unmapped read files.

Finally, click **Run Analysis** to begin the demultiplexing job.

You can monitor the progress of the job in the **Monitor** tab of the project. 

## Reference Materials
For advanced options for this demultiplexing module, please consult the [upstream documentation from viral-ngs](http://viral-ngs.readthedocs.org/en/latest/illumina.html?highlight=demultiplex)

The demux module makes use of the Picard tool suite, and more information can be found [here](https://broadinstitute.github.io/picard/command-line-overview.html)