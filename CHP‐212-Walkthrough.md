# CHP-212 ecLego3 Processing Walkthrough

# The dataset

We utilize the public [Oxford Nanopore Technologies (ONT) long-read sequencing data for the CHP-212 cell line](
https://www.ncbi.nlm.nih.gov/sra?LinkName=biosample_sra&from_uid=14521612&term=%22platform+oxford+nanopore%22[Properties]) ([SAMN14521612](https://www.ncbi.nlm.nih.gov/biosample/SAMN14521612)). This dataset is part of BioProjec [PRJNA622577](https://www.ncbi.nlm.nih.gov/bioproject/622577), which focuses on the structural characterization of ecDNA. (PMID: [33199677](https://pubmed.ncbi.nlm.nih.gov/33199677/) *"Enhancer hijacking determines extrachromosomal circular MYCN amplicon architecture in neuroblastoma"*)

| Subfolder | Description |
|---:|:---|
| **Experiment :** | [SRX8044102](https://www.ncbi.nlm.nih.gov/sra/SRX8044102[accn]) |
| **Description :** | CHP-212 Nanopore WGS |
| **Run :** | [SRR11467548](https://trace.ncbi.nlm.nih.gov/Traces?run=SRR11467548) |
| **Number of Reads :** | 1,554,048 |
| **Total bases (Mb) :** | 129,081 |


## ecLego3 Processing

### Installation

Clone the repository into your project directory (e.g., ```/my_project```) and run the setup script:

```bash
# Define your project directory
export PROJECTDIR=/my_project
cd ${PROJECTDIR}

# clone the repository
git clone --branch 'v3.2403.01' --depth 1 https://github.com/cheehongsg/ecLego.git

# Make scripts executable and initialize environment
cd ${PROJECTDIR}/ecLego && chmod u+x ./*.sh
./setup_ecLego.sh
```


### Data setup

#### Directory Template:

```
/my_project/data/
└── SRR11467548/
    └── SRR11467548.fastq.gz
```

By default, ecLego expects long-read FASTQ files to be nested in sample-specific subdirectories under ```/my_project/data```. Following this convention avoids the need for custom container mount configurations.

``` bash
export SAMPLEID=SRR11467548
export SAMPLEDIR=${PROJECTDIR}/data/${SAMPLEID}
# create data folder
[ ! -d "${SAMPLEDIR}" ] && mkdir -p "${SAMPLEDIR}"

# download & rename for consistency
cd ${SAMPLEDIR} && \
wget -O ${SAMPLEID}.fastq.gz \
ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR114/048/SRR11467548/SRR11467548_1.fastq.gz
```


### Running ecLego3

**Prerequisite:** Ensure Singularity or Apptainer is installed.

Once your environment is configured and the CHP-212 FASTQ data is correctly staged, the next phase involves tailoring the pipeline to the specific characteristics of the library. Because long-read datasets vary significantly in read length and depth, ecLego3 requires a preliminary "calibration" step. This ensures that the assembly parameters—specifically the overlap thresholds—are optimized for the data's N50 and N90 metrics.

#### 1. Generate Read Metrics

First, assess the read length distribution to determine the optimal parameters for CHP-212.

```bash
export SAMPLEID=SRR11467548
cd ${PROJECTDIR}/data/${SAMPLEID}

# Calculate FASTQ metrics
${PROJECTDIR}/ecLego/pipeline/getFastqMetrics.pl \
  ${SAMPLEID}.fastq.gz \
  | tee ${SAMPLEID}.fq.gz.metrics

# time output:
# real    3m33.123s
# user    3m29.116s
# sys     0m13.113s
```

Output:
```
# Total read length       : 12909632728
# Total reads             : 1554048
# N10 = 47082 (21794 reads, 1.40%)
# N30 = 29581 (92482 reads, 5.95%)
# N50 = 18830 (201890 reads, 12.99%)
# N70 = 10328 (386441 reads, 24.87%)
# N90 = 3868 (789803 reads, 50.82%)
# WARNING: N90 is less than 10kb, which will impact assembly.
# RECOMMENDATION: Consider using a minimum overlap threshold of 3500.
#
# Estimated coverage      : 4.03x
# Please set the number of reads per two-copy genome to 4
```

The output indicates that this is a shallow (4X) genome sequencing dataset. The automatic coverage detection will not function correctly at such shallow depth. More critically, the N90 is &lt;10 kb, and >50% of the reads are &le; 3868 bp. This will impact the assembly quality and it is recommended to lower the seed extension overlap down to 3500 bp (default: 5000 bp) to increase the sensitivity.


#### 2. Execute ecLego3 Pipeline

Apply the derived metrics to initiate the processing script, we tailor the parameters as recommended for CHP-212.

```bash
# Run drafting and refinement on SRR11467548 (CHP-212)
cd ${PROJECTDIR}/data/${SAMPLEID}
${PROJECTDIR}/ecLego/pipeline/ecLego3.draft.and.refine.sh \
  ${SAMPLEID}.fastq.gz \
  ${PROJECTDIR}/ecLego/pipeline/genomes/t2tv2.fasta \
  4 3500 \
  2>&1 | tee ${SAMPLEID}.ecLego3.run.log

# time output:
# real    52m46.145s
# user    309m44.309s
# sys     3m3.928s
```

**Quick Tip:** Monitoring the ```.log``` file in real-time allows you to catch potential configuration errors early in the drafting phase.


### ecDNA assembly results

With the optimized parameters (4X coverage and 3500 bp overlap) applied, the pipeline performs a multi-stage process of drafting, and refinement. Upon completion, ecLego3 generates a structured output directory. The results are split between a "working" directory for deep diagnostics and a "results" directory that contains high-level summaries, visualizations, and finalized ecDNA sequences.

#### Sample Directory Template:

```
/my_project/data/
└── SRR11467548/
    ├── SRR11467548.fastq.gz-results
    └── SRR11467548.fastq.gz-ecLegoV3
```

| Subfolder | Description |
|:---|:---|
| SRR11467548.fastq.gz-results | Informative results harvested from working directory *&lt;FASTQ&gt;*-ecLegoV3 |
| SRR11467548.fastq.gz-ecLegoV3 | Working directory |


#### Results Directory Template:

```
/my_project/data/SRR11467548/SRR11467548.fastq.gz-results
├── subpopulations
│   └── subgraph_8_1
├── triage
│   └── subgraph_8_1
│       ├── refgenome
│       ├── assembly
│       └── intermediate
├── SRR11467548.fq.gz.metrics
├── exec
├── draft_genomes
└── refined_genomes
```


#### Subfolder: subpopulations

Refined clusters of circular genomes, derived from shared segments, are stored in the ```subpopulations``` folder. Each sub-species sequence is generated by merging variants into a **final circular representation**, located within the ```subgraph_<cluster_id>_<refined_id>``` directory.

#### Subfolder: subpopulations/subgraph_8_1

| Subfolder/File | Description |
|:---|:---|
| SRR11467548.sG8.cn4.disjointcyclic.gv.<br/>graphvizonline.html | web browser friendly disjointcyclic subgraphs |
| SRR11467548.sG8.cn4.disjointcyclic.gv.<br/>min25kb.overview.xls | table of disjointcyclic subgraphs with genome size &ge; 25 kb |
| SRR11467548.sG8.cn4.disjointcyclic.gv.<br/>overview.xls | table of disjointcyclic subgraphs |
| SRR11467548.sG8_1.CGs.rep.anno.bam | disjointcyclic subgraphs alignments against the reference genome<br/>Useful bam tags:<br/>ZG - subgraph id (e.g. SRR11467548.sG8_1_01/rc)<br/>ZO - subgraph id suffixed with read fragment ordering (e.g. SRR11467548.sG8_1_01/rc_05/07) |
| SRR11467548.sG8_1.CGs.alignment.table.xls | table of disjointcyclic subgraphs alignments |
| SRR11467548.sG8_1.CGs.breakpoints.*bed | genome browser friendly disjointcyclic subgraphs alignments breakpoints |
| SRR11467548.sG8_1.CGs.breakpoints.*xls | table of disjointcyclic subgraphs alignments breakpoints |
| SRR11467548.sG8_1.CGs.bam.pass.*vcf | Variants of subpopulations (against reference genome) |
| SRR11467548.sG8_1*.fa | Subpopulations sequence in fasta format |
| SRR11467548.cn4.candidates.ci3500.<br/>asref.assembly.bam.raw.ge4.vcf | Variants of subpopulations (against circular genome) |
| setup.sh<br/>process.sh<br/>refine.sh | bash scripts that generate subpopulations fasta sequence, SVs calling and summary data files. |
| setup.run.log<br/>process.run.log<br/>refine.run.log | run logs of the corresponding bash scripts. |


**NOTE:** Multi-threaded Flye may not maintain the same order of execution. Thus, the subgraph id and refined subgraph id from your run on the same data may not have the same id.

**Quick Tip:** The ```setup.sh``` utility leverages ```makeGenome.pl``` to construct circular sequences, providing the flexibility to define contig arrangement via ```--path``` and adjust the linearized starting origin with ```--rotate```.


#### Subfolder: triage

While the subpopulations folder provides the finalized, high-confidence circular sequences, it is often necessary to "triage" the underlying evidence. The triage directory provides the raw alignment data and variant calls that support the final assembly. This is particularly useful for researchers who need to manually inspect the breakpoints or evaluate the heterogeneity of the ecDNA population using genome browsers like IGV.

#### Subfolder: triage/subgraph_8_1/refgenome

**Purpose:** This folder contains the alignment of candidate circular DNA reads back to the reference genome (e.g., T2T-v2). We use this to validate the genomic origins of the ecDNA fragments, identify structural variant breakpoints relative to the native chromosomes, and confirm that the reads clustered into this subgraph belong to the expected genomic loci (such as the $MYCN$ region in CHP-212).

| Files | Description |
|:---|:---|
| SRR11467548.cn4.disjointcyclic.gv.subgraph_8.<br/>assembly.bam{,bai} | Alignments of the final assembly contigs back to the reference genome to identify genomic coordinates. |
| SRR11467548.cn4.disjointcyclic.gv.subgraph_8.<br/>{bam,bam.bai,bam.2cn_4.bw,fastq} | Raw candidate reads and BigWig coverage tracks aligned to the reference genome for depth visualization. |
| SRR11467548.subgraph_8.candidates.ci3500.<br/>graph_before_rr.{bam,bam.bai,bam.2cn_4.bw} | Alignments of the initial graph assembly (pre-repeat reduction) to the reference genome. |


#### Subfolder: triage/subgraph_8_1/assembly

**Purpose:** These files represent the "self-validation" phase. By aligning the source reads back to the de novo assembly produced by Flye, we can assess the internal consistency of the reconstructed circular genome. High mapping quality and uniform coverage across the circular join indicate a high-confidence assembly.

| Files | Description |
|:---|:---|
| SRR11467548.cn4.candidates.ci3500.<br/>asref.assembly.bam{,bai} | Source reads mapped back to the refined assembly to verify reconstruction accuracy. |
| SRR11467548.cn4.candidates.ci3500.<br/>asref.assembly.SA.{bam,bam.bai,bam.2cn_4.bw,readids} | Split-read alignments (Supplementary Alignments) used to confirm complex structural junctions. |
| SRR11467548.cn4.candidates.ci3500.<br/>asref.assembly.bam.{pass,raw}.vcf* | Variants identified within the ecDNA population compared to the assembly consensus. |
| SRR11467548.cn4.disjointcyclic.gv.subgraph_8.graph_before_rr.<br/>asref.assembly.bam{,bai} | Pre-reduction contigs mapped back to the refined assembly. |


#### Subfolder: triage/subgraph_8_1/intermediate

**Purpose:** These files serve as a "raw" baseline to compare against the final refined assembly. By looking at the graph before repeat reduction, you can determine if low-frequency structural variants or complex nested repeats were present in the initial assembly but removed during later polishing stages.

| Files | Description |
|:---|:---|
| SRR11467548.cn4.candidates.ci3500.<br/>asref.graph_before_rr.{bam,bam.bai} | Alignments of the original long reads back to the initial, unreduced assembly graph. This is used to check the "raw" mapping support for initial contigs. |
| SRR11467548.cn4.candidates.ci3500.<br/>asref.graph_before_rr.SA.{bam,bam.bai,bam.2cn_4.bw,readids} | Supplementary Alignments (SA) and coverage tracks for the initial graph. The readids file lists specific reads that span unreduced junctions, which is vital for troubleshooting chimeric assemblies. |
| SRR11467548.cn4.candidates.ci3500.<br/>asref.graph_before_rr.bam.{pass,raw}.vcf* | Initial variant calls against the pre-reduction assembly. Comparing these to the final VCFs helps identify variants that might have been lost during the repeat-cleaning process. |


#### Intermediate Diagnostic Outputs

The final section of the results contains the building blocks of the assembly. These are essential if the automated refinement fails or if the ecDNA structure is particularly complex.

| Subfolder/File | Description |
|:---|:---|
| SRR11467548.fq.gz.metrics | FASTQ sequencing metrics |
| exec | Contains the exact shell commands and environment variables used, ensuring reproducibility of the CHP-212 run. |
| draft_genomes | The initial output from Flye; useful for seeing the raw connectivity before ecLego's circular refinement. |
| refined_genomes | Refinement of draft *de novo* assembly, representing the most accurate version of the ecDNA sequence. |


**NOTE:** Researchers seeking to quantify mitochondrial architecture are encouraged to utilize [Mitoscope](https://github.com/czakarian/mitoscope) (https://github.com/czakarian/mitoscope). Mitoscope provides a more robust, specialized toolkit for resolving the unique spatio-temporal complexities of the mitochondrial chondriome.


## Citations
"An Atlas of Extrachromosomal DNA Structures Illuminates Its Evolution and Biogenesis in Cancer" [DOI:10.64898/2025.12.24.696443](https://doi.org/10.64898/2025.12.24.696443)

