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

Note: he present analysis is purely explorative and doe not provide guidelines to declare a run failed.

## Data

The amplicon sequencing data used in this project was extratcted from sezveral Core projects where the same Zymo control DNA was amplified and sequenced using the Pacbio protocol and various combinations of pbarcodes primers (depending on teeach project).

### Mock community

The paper reports results obtained from the version#1 mock community available from Zymo.

![Park2021-fig1.png](https://github.com/splaisan/analyses/blob/main/pictures/Park2021-fig1.png)

*[[back-to-top](#top)]*  

### Sequencing DATA

The read data was extracted from several project results folders as multi-fastQ files and labelled by the project internal code.

Two text files were produced to describe and annotate the data and are reproduced below

* run_samples.tsv

| sample-id           | absolute-file-path                                                    |
|---------------------|-----------------------------------------------------------------------|
| 4170_bc1005--bc1096 | /data/analyses/Zymo-SequelIIe-Hifi/reads/4170_bc1005--bc1096.fastq.gz |
| 4285_bc1022--bc1107 | /data/analyses/Zymo-SequelIIe-Hifi/reads/4285_bc1022--bc1107.fastq.gz |
| 4296_bc1022--bc1060 | /data/analyses/Zymo-SequelIIe-Hifi/reads/4296_bc1022--bc1060.fastq.gz |
| 4112_bc1008--bc1075 | /data/analyses/Zymo-SequelIIe-Hifi/reads/4112_bc1008--bc1075.fastq.gz |
| 4128_bc1005--bc1107 | /data/analyses/Zymo-SequelIIe-Hifi/reads/4128_bc1005--bc1107.fastq.gz |
| 4128_bc1005--bc1107 | /data/analyses/Zymo-SequelIIe-Hifi/reads/4128_bc1005--bc1107.fastq.gz |
| 4356_bc1005--bc1112 | /data/analyses/Zymo-SequelIIe-Hifi/reads/4356_bc1005--bc1112.fastq.gz |

* run_metadata.tsv

\footnotesize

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

Several published tools were used with PacBio 16S long read amplicons. 

The tools often use DADA2 for the processing of the amplicon data and SILVA as database for the classification of the obtained OTU (Operational taxonomic unit) or ASV (*amplicon sequence variant*) entities. The latest version of SILVA (v138.1) <sup name="a3">[3](#silvadb)</sup> is currently chosen for classification as it represents the mosty up-to-date normalized set of bacterial references.

**Note:** A OTU is often associated with s single organism, this is not necessarily true for an ASV which could correspond to a specific 16S copy of a given organism, provided most bacteria (and likely other organisms too) have multiple distinct copies of the rRNA genes, each harboring sequence variations (hence the name ASV). For this reason, summing up the ASV copies will not give the count of individual organism but instead create counts larger than the truth.

### pb-16S-nf

We describe here a new nextflow pipeline **[pb-16S-nf](https://github.com/PacificBiosciences/pb-16S-nf) developed by **Khi Pin, Chua** (\@proteinosome) as part of the Pacbio open code hosted on github and which can be used to analyze data obtained with the **[Pacbio 16S method](https://www.pacb.com/wp-content/uploads/Procedure-checklist-Amplification-of-bacterial-full-length-16S-rRNA-gene-with-barcoded-primers.pdf). Khi Pin is actively developing this package further and was very helpful in developing this code and correcting a few issues.

**NOTE:** This Nextflow pipeline is designed to process PacBio HiFi full-length 16S data into high quality amplicon sequence variants (ASVs) using **[QIIME2](https://qiime2.org/)** and **[DADA2](https://benjjneb.github.io/dada2/)**. It provides a set of visualization through the QIIME 2 framework for interactive plotting. The pipeline generates a HTML report for the important statistics and top taxonomies>> (**[taken from the github page](https://github.com/PacificBiosciences/pb-16S-nf)**).

The Nextflow pipeline depends on two text files and a matching folder of demultiplexed HiFi fastq files produced by the SMRTLink platform.

The pipeline performs a number pre-processing steps followed by DADA2 and Qiime2 commands. All of it integrated and standardized for ease of use.

The general workflow is shown in the next figure

\begin{center}

\includegraphics[width=500pt]{pictures/pipeline_workflow.png}

\end{center}

\newpage


*[[back-to-top](#top)]*  

## Results

*[[back-to-top](#top)]*  

## Discussion

*[[back-to-top](#top)]*  

## References

<a name="Park2021">1</a>: Park et al, 2021 ([doi](https://doi.org/10.3389/fmicb.2021.715500)) [↩](#a1)<br>
<a name="SRAtools">2</a>: NCBI SRA tools on github ([link](https://github.com/ncbi/sra-tools)) [↩](#a2)<br>
<a name="silvadb">3</a>: SILVA database v138.1 ([link](https://www.arb-silva.de/documentation/release-1381/)) [↩](#a3)<br>
<a name="dada22016">4</a>: Callahan et al, 2016 ([doi](https://doi.org/10.1038/nmeth.3869)) [↩](#a4)<br>
<a name="dada2tut">5</a>: DADA2 v1.16 github.io tutorial ([link](https://benjjneb.github.io/dada2/tutorial.html)) [↩](#a5)<br>
<a name="dada22019">4b</a>: Callahan et al, 2019 ([doi](https://doi.org/10.1093/nar/gkz569)) [↩](#a4b)<br>
<a name="dadasnake2020">6</a>: Weißbecker et al, 2020 ([doi](https://doi.org/10.1093/gigascience/giaa135)) [↩](#a6)<br>
<a name="lotus22021">7</a>: Özkurt et al, 2021 ([doi](https://doi.org/10.1101/2021.12.24.474111), [link](http://lotus2.earlham.ac.uk/index.php)) [↩](#a7)<br>
<a name="Ampliseq">8</a>: Straub et al, 2020 ([doi](https://doi.org/10.3389/fmicb.2020.550420), [link](https://nf-co.re/ampliseq)) [↩](#a8)<br>
 
*[[back-to-top](#top)]*