<sub>_(last edit: 2022-12-21)_</sub>

### Table of Contents

**[Aim](#aim)**

**[DATA](#data)**

* **[Mock community](#mock-community)**
* **[Sequencing DATA](#sequencing-data)**

**[Selected tools](#selected-tools)**

* **[pb-16S-nf](#pb16snf)**

**[Results](#results)**

**[Discussion](#discussion)**

**[References](#references)**

<hr>

## Aim

This page reports the analysis of internal read-sets for the Zymo community obtained from several projects and looks for outlier samples and therefore suspicious runs. 

**Note:** The present analysis is purely explorative and does not provide guidelines to classify a run as 'good' or 'failed'.

## Data

The amplicon sequencing data used in this project was extratcted from several Nucleomics Core projects where the same Zymo control DNA was amplified and sequenced using the Pacbio protocol and various combinations of barcodes primers (depending on each project).

### Mock community

The paper reports results obtained from the version#1 mock community available from Zymo.
In order to validate the workflow, we collected barcoded positive control samples from 5 Nucleomics Core 16S Sequel-IIe experiments and used them to compare pb-16S-nf results to the theoretical distribution present in the **[Zymo mock community](https://files.zymoresearch.com/datasheets/ds1706_zymobiomics_microbial_community_standards_data_sheet.pdf)**

![](https://github.com/splaisan/analyses/blob/main/pictures/Zymo_D6305_distribution.png?raw=true)

*[[back-to-top](#top)]*  

### Sequencing DATA

The read data was extracted from several project results folders as multi-fastQ files and labelled by the project internal code.

Two text files were produced to describe and annotate the data and are reproduced below. 

**Note:** The columns shown here are required (and their names should be set as shown)

* **run_samples.tsv**

| sample-id           | absolute-file-path                                                    |
|---------------------|-----------------------------------------------------------------------|
| 4170_bc1005--bc1096 | /data/analyses/Zymo-SequelIIe-Hifi/reads/4170_bc1005--bc1096.fastq.gz |
| 4285_bc1022--bc1107 | /data/analyses/Zymo-SequelIIe-Hifi/reads/4285_bc1022--bc1107.fastq.gz |
| 4296_bc1022--bc1060 | /data/analyses/Zymo-SequelIIe-Hifi/reads/4296_bc1022--bc1060.fastq.gz |
| 4112_bc1008--bc1075 | /data/analyses/Zymo-SequelIIe-Hifi/reads/4112_bc1008--bc1075.fastq.gz |
| 4128_bc1005--bc1107 | /data/analyses/Zymo-SequelIIe-Hifi/reads/4128_bc1005--bc1107.fastq.gz |
| 4356_bc1005--bc1112 | /data/analyses/Zymo-SequelIIe-Hifi/reads/4356_bc1005--bc1112.fastq.gz |

* **run_metadata.tsv**

| sample_name         | condition |
|---------------------|-----------|
| 4170_bc1005--bc1096 | control   |
| 4285_bc1022--bc1107 | control   |
| 4296_bc1022--bc1060 | control   |
| 4112_bc1008--bc1075 | control   |
| 4128_bc1005--bc1107 | control   |
| 4356_bc1005--bc1112 | control   |

**Note:** additional metadata columns can be added to the right of the metadata file and will be fowarded in the QIIME objects for later use.

*[[back-to-top](#top)]*  

## Selected tools

Several published tools were used with PacBio 16S long read amplicons. These tools often use DADA2 for the processing of the amplicon data and SILVA as database for the classification of the obtained OTU (Operational taxonomic unit) or ASV (*amplicon sequence variant*) entities. The latest version of SILVA (v138.1) <sup name="a3">[3](#silvadb)</sup> is currently chosen for classification as it represents the mosty up-to-date normalized set of bacterial references.

**Note:** An **OTU** (*operating taxonomic unit*) is often associated with s single organism, this is not necessarily true for an **ASV** (*amplicon specific variant*) which can correspond to a single 16S copy of a given organism, provided most bacteria (and likely other organisms too) have multiple distinct copies of the rRNA genes, each harboring sequence variations (hence the name *ASV*). For this reason, summing up the ASV copies will not give the count of individual organism but instead produce counts larger than the true cellular abundance (*[further discussed here](https://www.zymoresearch.com/blogs/blog/microbiome-informatics-otu-vs-asv)*).

**Note:** The copy number of rDNA genes in bacteria can vary a lot and contribute to 16S counts appear deferentially affected depending on the bacterial host. This is well documented in the **[Zymo protocol document ](https://files.zymoresearch.com/protocols/_d6305_d6306_zymobiomics_microbial_community_dna_standard.pdf)** for the mock community used in this experiment.

![](https://github.com/splaisan/analyses/blob/main/pictures/Zymo_copynumber.png?raw=true)
![](https://github.com/splaisan/analyses/blob/main/pictures/Zymo_copynumber2.png?raw=true)

**Note:** the two yeast samples present in the Zymo DNA are not amplified by the 16S-specific primers, and hence absent from the data.

### pb-16S-nf

We describe here a new nextflow pipeline **[pb-16S-nf](https://github.com/PacificBiosciences/pb-16S-nf) developed by **Khi Pin, Chua** (\@proteinosome) as part of the Pacbio open code hosted on github and which can be used to analyze data obtained with the **[Pacbio 16S method](https://www.pacb.com/wp-content/uploads/Procedure-checklist-Amplification-of-bacterial-full-length-16S-rRNA-gene-with-barcoded-primers.pdf). Khi Pin is actively developing this package further and was very helpful in developing this code and correcting a few issues.

**Note:** This Nextflow pipeline is designed to process PacBio HiFi full-length 16S data into high quality amplicon sequence variants (ASVs) using **[QIIME2](https://qiime2.org/)** and **[DADA2](https://benjjneb.github.io/dada2/)**. It provides a set of visualization through the QIIME 2 framework for interactive plotting. The pipeline generates a HTML report for the important statistics and top taxonomies>> (**[taken from the github page](https://github.com/PacificBiosciences/pb-16S-nf)**).

The Nextflow pipeline depends on two text files and a matching folder of demultiplexed HiFi fastq files produced by the SMRTLink platform.

The pipeline performs a number pre-processing steps followed by DADA2 and Qiime2 commands. All of it integrated and standardized for ease of use.

The general workflow is shown in the next figure

![](https://github.com/splaisan/analyses/blob/main/pictures/pb-16S-nf_pipeline_workflow.png?raw=true)

## Nextflow install and setup

The nextflow pipeline is available from github and should be cloned locally on the analysis server. After download of the github repo, the first nextflow run gets 3 Docker images and downloads the classification databases.

During the first run, the docker components (N=3) will be downloaded and installed in the default Docker cache on the server 

* kpinpb/pb-16s-nf-tools
* kpinpb/pb-16s-nf-qiime
* kpinpb/pb-16s-vis

*[[back-to-top](#top)]*  

## Results

Running the nextflow pipeline is very simple and only requires a few arguments to define inputs and outputs and tune the run parameters.

**Note:** By default, the rarefaction depth is computed automatically to include 80% of the samples. In circumstances where all samples need to be included, an arbitrary depth based on the smaller sample(s) can be given as argument in the run command ```--rarefaction_depth <observed smaller depth>``` using the read QC to define the cutoff value.

An example command is provided next with some custome arguments including an arbitrary rarefaction limit.

```
tooldir="/opt/biotools/pb-16S-nf"
cd ${tooldir}

# use >= 32 cpu for good performance
cpu=32
infolder=<path-to-your-working-folder>
sample_file=${infolder}/run_samples.tsv
metadata_file=${infolder}/run_metadata.tsv
outfolder=<result-folder-name>
rarefaction=10000

nextflow run main.nf \
  --input ${sample_file} \
  --metadata ${metadata_file} \
  --outdir ${outfolder}_10k \
  --dada2_cpu ${cpu} \
  --vsearch_cpu ${cpu} \
  --cutadapt_cpu ${cpu} \
  --rarefaction_depth ${rarefaction} \
  -profile docker
```

*[[back-to-top](#top)]*  

## Discussion

*[[back-to-top](#top)]*  

## References

<a name="silvadb">3</a>: SILVA database v138.1 ([link](https://www.arb-silva.de/documentation/release-1381/)) [↩](#a3)<br>
<br>
 
*[[back-to-top](#top)]*