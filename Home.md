# ecLego3 - circular genomes asssembly from long-read data

The predecessor ecLego (2018-2022) uses a reference mapping approach to address the circular genomes structure with success. However, the quality of the reference is pivotal and such anchors make complete structure interpretation difficult in certain scenarios.

As with personalized genomes, each ecDNA (circular genome) population is unique and should serve as the backbone for its analyses. To advance ecDNA structural characterization, we devised ecLego3, a customized circular genome assembler workflow, to comprehensively reconstruct ecDNA molecular structures and dissect their diversity from long-read whole genome sequence (lrWGS) data.

## Approach

```mermaid
flowchart TD
    A([Start]) --> B[lrWGS<br/>// fastq] --> C[Extract amplified reads<br/>// k-mer, CN&gt;2] --> D[metaFlye<br/>// de novo assembly] --> E[Circular Genomes<br/>from consensus<br/>edge graphs] --> F([draft subgraphs])

    G([draft subgraphs]) --> H[Extract long-reads<br/>supporting CGs<br/>// shared ≥5K k-mer counts] --> I[metaFlye<br/>de novo assembly] --> J[Polished CGs w/<br/>quantifications] --> K([refined subgraphs])

    L([refined subgraphs]) --> M[Align long-reads<br/>back to CGs] --> N[SV calling<br/>// Sniffles2] --> O[Retain SVs &ge;1 kb;<br/>&gt;1/2 cn] --> P[Generate CG<br/>sub-species] --> Q([sub-populations])
```

1. The ecLego3 pipeline performs the k-mer based enrichment of ecDNA reads by identifying k-mers (k=29) present in the long-read data. A coverage threshold is established for the k-mer spectrum, representing the expected abundance for sequences within the diploid nuclear genome. All k-mer analysis are performed with KMC3 (v3.2.1).
2. Next, these enriched long reads are assembled using metaFlye (v2.9.1). MetaFlye utilizes a de Bruijn graph (DBG) approach to assemble contigs (disjointigs) and construct a repeat graph. Read mapping is employed to further resolve this repeat graph.
3. ecLego3 traverses the assembled graph and eliminates edges likely belonging to the linear chromosomes (i.e., edges connecting to terminal vertices). The remaining graph is expected to be cyclic, representing the potential circular structure of ecDNA molecules.
4. Comprehensive set of long reads supporting this cyclic graph are identified using the k-mer approach. These reads are subjected to de novo assembly, potentially leading to longer contigs and simplified assembly interpretation.
5. The long reads are subsequently mapped back to the re-assemblies, and structural variations (SVs) are identified using Sniffles2 (v2.3.3).
6. Finally, the identified SVs are integrated into the re-assemblies to generate assemblies representing the various ecDNA sub-populations within the sample.


## Using ecLego3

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


### Long-read data setup

By default, ecLego expects long-read FASTQ files to be nested in sample-specific subdirectories under ```/my_project/data```. Following this convention avoids the need for custom container mount configurations.


#### Directory Template:

```
/my_project/data/
└── [Sample_ID]/
    └── [Sample_ID].fastq.gz
```


### Running ecLego3

**Prerequisite:** Ensure Singularity or Apptainer is installed.


#### 1. Generate Read Metrics

First, assess the read length distribution to determine the optimal parameters for your sample.

```bash
export SAMPLEID=my_sample
cd ${PROJECTDIR}/data/${SAMPLEID}

# Calculate FASTQ metrics
${PROJECTDIR}/ecLego/pipeline/getFastqMetrics.pl \
  ${SAMPLEID}.fastq.gz \
  | tee ${SAMPLEID}.fq.gz.metrics
```


#### 2. Execute ecLego3 Pipeline

Apply your derived metrics to initiate the processing script, tailoring parameters as recommended for your sample.

```bash
# Run drafting and refinement
cd ${PROJECTDIR}/data/${SAMPLEID}
${PROJECTDIR}/ecLego/pipeline/ecLego3.draft.and.refine.sh \
  ${SAMPLEID}.fastq.gz \
  ${PROJECTDIR}/ecLego/pipeline/genomes/t2tv2.fasta \
  2>&1 | tee ${SAMPLEID}.ecLego3.run.log
```

**Quick Tip:** Monitoring the ```.log``` file in real-time allows you to catch potential configuration errors early in the drafting phase.


### Parameter Reference

| Position | Parameter | Description | Example Value |
|:---:|---|---|---|
| 1 | Input FASTQ | Path to the long-read sequencing data (compressed). | sample.fastq.gz |
| 2 | Reference FASTA | Path to the reference genome assembly. For visualization. | t2tv2.fasta |
| 3 | Coverage (2CN); *optional* | Expected diploid read coverage. | *unspecified* |
| 4 | Seed Overlap (bp); *optional* | Seed extension overlap threshold for support reads selection. | *unspecified* |
| 5 | Assembly Overlap (bp); *optional* | Extension overlap threshold for assembly. | *unspecified* |


### Output Files

| File | Description |
|---|---|
| *.metrics | Updated read statistics and coverage estimations for the final assembly. |
| *.ecDNA.fasta | The final reconstructed sequences of identified ecDNA structures. |
| *.refined.bam | Refined long-read alignments to the reconstructed ecDNA amplicons. |
| *.cycles.txt | A summary of the identified circular paths and segment coordinates. |
| *.ecLego3.run.log | The complete execution log, including timestamps and tool parameters. |

**TODO: write up the output files**


### ecDNA assembly resources consumption

- recommended 20 cores
- 32 GB memory (for error rate &lt; 3%, or higher memory for higher error rate)
- 3-12 hours runtime


### Case Studies and Implementation Examples

To demonstrate the practical application of the ecLego3 pipeline across different genomic architectures, we have provided detailed walkthroughs for two distinct datasets. These examples illustrate how the tool handles varying levels of structural complexity and sequencing depth:

* **Sample CHP-212 (Neuroblastoma):** This example focuses on a clinical tumor sample known for $MYCN$ amplifications. It is particularly useful for users looking to validate their setup quickly with a lower coverage sequencing data. [[CHP-212 Processing Walkthrough](CHP‐212-Walkthrough)]


* **Cell Line B171 (Glioblastoma):** Characterized by $MDM4$ amplification and standard sequencing depth (~30X), this line serves as a benchmark for the pipeline’s performance. [[B171 Processing Walkthrough](B171-Walkthrough)]


### Pipeline Limitations and Technical Refinements

- **Workflow Migration**: Transitioning the architecture to a Nextflow framework to facilitate dynamic resource allocation and optimize multi-core task parallelization.

- **Algorithmic Curation**: Implementation of rigorous automated filtering protocols to identify and exclude spurious circular genome assemblies.

- **Autonomous Stratification**: Development of fully automated pipelines for the characterization and distribution analysis of genetic subpopulations.

- **Modular Expansion**: Integration of comprehensive downstream modules for comparative analysis and functional annotation.


## Acknowledgements
* Our collaborators at Chang Gung Memorial Hospital, Linkou, Taiwan
* Albert H. Kim and the Tumor Bank of the Brain Tumor Center, St. Louis
* JGM GT team, esp. Chew Yee NGAN and Meihong LI
* Wei Lab; Aziz Taghbalout
* [Flye](https://github.com/fenderglass/Flye/) (https://github.com/fenderglass/Flye/).
* [KMC3](https://github.com/refresh-bio/KMC)(https://github.com/refresh-bio/KMC)
* [Sniffles2](https://github.com/fritzsedlazeck/Sniffles)(https://github.com/fritzsedlazeck/Sniffles)


## Citations
"An Atlas of Extrachromosomal DNA Structures Illuminates Its Evolution and Biogenesis in Cancer" [DOI:10.64898/2025.12.24.696443](https://doi.org/10.64898/2025.12.24.696443)

