# Mitogenome Assembly Pipeline Design Document
Haley Atkins, Roza Gawin, Pranati Sukh, Vir Trivedi
Last Updated: 03/15/2024

## Overview 
Mitochondrial genes serve as fundamental genetic markers, important for their distinct characteristics such as maternal inheritance and minimal recombination, which offer unparalleled insights into population genetic variation and structure. These genes, found within the mitogenome, are subject to selective pressures due to their viral roles in respiration and energy production, constrained by the co-evolution of nuclear and mitochondrial genes. The circular nature of the mitochondrial genome, coupled with its rapid evolution and easy amplification, makes it a preferred marker for taxonomic systematics and phylogenetic analyses. Complete mitogenomic sequences are thought to have better phylogenetic accuracy and reliability compared to individual genes or gene subsets. Across animal species, mitochondrial DNA (mtDNA) contains essential protein-coding rRNA and tRNA genes, alongside limited non-coding regions, characterized by maternal transmission, absence of recombination, and an elevated mutation rate relative to nuclear DNA. These properties make mtDNA an invaluable tool for reconstructing phylogenetic histories, allowing us to trace individual lineages and facilitate comparisons within populations and across distantly related species. 

In marine ecosystems, species such as the jack silverside (Atherinopsis californiensis), commonly known as ‘jacksmelt’, illustrate the application of mitochondrial genetic markers. A. Californiensis, a pelagic schooling fish found along the Pacific coast from Yaquina Bay, Oregon to Baja California Sur, Mexico, is known for its omnivorous diet, which enables it to thrive in diverse habitats ranging from sand beaches to estuaries and kelp forests. Its nearshore distribution makes it a frequent target for recreational anglers, highlighting the practical importance of mitochondrial genetics in understanding and managing marine biodiversity. 
This pipeline provides a way to assemble a complete and annotated mitogenome from Illumina sequencing reads. For this project the ultimate goal is to eventually create a database of annotated fish mitogenomes to reference when conducting eDNA studies. eDNA is another analysis that enhances the potential for understanding and managing marine biodiversity. Environmental DNA (eDNA) refers to the genetic material released by organisms into their environment, like bodies of water, where it can be sampled and analyzed to detect the presence of species without directly observing them. eDNA studies can provide valuable insights into the species’ distribution, abundance, and habitat preferences, aiding in conservation efforts and management strategies.

The assembled mitogenome will be annotated and generate a complete mitochondrial genome of a species. For this project the ultimate goal is creating a  to support evolutionary relationships of that species, and provide a foundation for future assessments to fill data gaps on population structure and genetic diversity. This pipeline also aims to create a reference database for eDNA studies. 

### References 
Shew J., & Lema, S. (2022). Mitochondrial genome of the jack silverside, _Atherinopsis californiensis_ (Atherinopsidae, Atheriniformes), a nearshore fish of the California Current Ecosystem  [https://doi.org/10.1080/23802359.2022.2158047](https://doi.org/10.1080/23802359.2022.2158047)

National Oceanic and Atmospheric Administration (NOAA). (n.d.). eDNA (Environmental DNA). [https://oceanexplorer.noaa.gov/technology/edna/edna.html](https://oceanexplorer.noaa.gov/technology/edna/edna.html)
## Context 
Mitochondrial genomes are integral to understanding biological diversity and evolution. By studying mitochondrial genomes more extensively, we can obtain valuable insights into various biological processes. In the context of our project, there are studies that have assembled mitogenomes, but there is no general method for assembly that works for any fish species. To remedy this issue, this pipeline will create a subset of reads from SRA FASTQ files to only include those in the mitochondrial genome for mitogenome assembly. Once the mitogenome is assembled, the genes are also annotated. Therefore, the complete mitochondrial genome can be used for biodiversity assessments in different ecosystems. Such data can provide insight into evolutionary relationships and history and can be used for further analysis of building phylogenetic trees as well as other applications such as serving as references for eDNA studies.

## Goals
* Goals: 
     * Develop a tutorial to conduct mitogenome assembly from Illumina reads and annotate the assembled mitogenome.
     * Make pipeline easily modifiable for other fish species
     * Make pipeline instructions clear for easy reproducibility and modifications
* Non-Goals:
     * Don’t need to assemble multiple mitogenomes (will use data from the paper provided)
     * Don't need to build phylogenetic tree
     * Don’t need to create mitogenome database for eDNA studies, just generate mitogenome assembly and annotation in a structure that can * * * easily be added to a database
     * Don’t need to generate mitogenome map or visualization, but can if time permits

## Proposed Solution 
### Steps
1. Download SRA FASTQ files
2. Evaluate read quality using __FastQC__
     * Input: Raw sequencing data: FASTQ files
     * Output: Summary graphs and tables to help assess read quality
3. Assemble the mitochondrial genome using __SMART2__
     * Inputs:
          * Sample Name
          * Seed gene file, FASTA format
          * Illumina DNA-Seq reads, paired-end FASTQ format
     * Outputs:
          * Consensus sequences FASTA file (assembled mitogenome)
          * Annotation
          * Compressed tar archive: images and plots of assemblies graphs, clusters, and annotation
          * Report file
4. Run alignment of raw FASTQ files with the assembled mitogenome from SMART2 (FASTA) using __Bowtie2__
     * Raw illumina reads first trimmed using __fastp__ to remove sequencing adaptors
     * Inputs:
          * Mitogenome FASTA as reference genome
          * Raw FASTQ files to be aligned
     * Outputs: SAM file of alignments
     * Reads filtered to include only reads that aligned to the mitogenome - only those reads  will be used for the following steps
5. Run reassembly of mitogenome using __SEQUENCHER__ application by GeneCodes Corp
     * Input: Filtered reads (FASTQ)
     * Output: Assembled mitogenome (FASTA)
6. Annotate the genes of the assembled mitogenome using __MitoFish__
     * Input: Assembled mitogenome (FASTA)
     * Outputs:
          * Coordinate-adjusted sequence file
          * Annotation results file
          * Annotation-results image file
          * Log file
7. Time permitting: Further analysis and outputs
     * Visualization of mitogenome using __proksee.ca__
     * Other analysis or visualization

![Mitogenome (6)](https://github.com/rozgaw/MitogenomeAssemblyPipeline/assets/160544471/9563c3f7-e39a-4aaa-aded-7f1967922bef)

## Milestones 

<img width="368" alt="Milestones" src="https://github.com/rozgaw/MitogenomeAssemblyPipeline/assets/160544471/e8e6bf0d-8b61-4e6d-a73a-02c77b3ec3ba">


| Week         | Haley             | Roza              | Vir          | Pranati          |
| ------------ | ------------------| ----------------- | ------------ | ---------------- | 
| 1: 3/11-15   | Finish design doc | Finish design doc | intro slides | milestones slides|
| 2: 3/18-22   | Download SRA files| Download SRA files|Download SRA files|Download SRA files|
| 3: 3/25-29   | work on progress pres| work on progress pres| work on progress pres| work on progress pres|
| 4: 4/1-5.    |                   |                  |              |                  |
|5: 4/8-12.    | work on progress pres| work on progress pres| work on progress pres| work on progress pres|
|6:  4/15-19.  | Make sure everything runs properly| Make sure everything runs properly|   |      |
|7: 4/22-26    |Final presentations| Final presentations| Final presentations| Final presentations|
|8: 4/29-5/3.  | Turn it in!       | Turn it in!       |Turn it in!   | Turn it in!      |













