# Mitogenome Assembly Pipeline Design Document
Haley Atkins, Roza Gawin, Pranati Sukh, Vir Trivedi

Last Updated: 03/15/2024

* **This wiki shows the initial design and proposed implementation.**
* **For the current solutions and pipeline, refer to the README file.**

## Overview 
Mitochondrial genes serve as fundamental genetic markers, important for their distinct characteristics such as maternal inheritance and minimal recombination, which offer unparalleled insights into population genetic variation and structure. These genes, found within the mitogenome, are subject to selective pressures due to their viral roles in respiration and energy production, constrained by the co-evolution of nuclear and mitochondrial genes. The circular nature of the mitochondrial genome, coupled with its rapid evolution and easy amplification, makes it a preferred marker for taxonomic systematics and phylogenetic analyses. Complete mitogenomic sequences are thought to have better phylogenetic accuracy and reliability compared to individual genes or gene subsets. Across animal species, mitochondrial DNA (mtDNA) contains essential protein-coding rRNA and tRNA genes, alongside limited non-coding regions, characterized by maternal transmission, absence of recombination, and an elevated mutation rate relative to nuclear DNA. These properties make mtDNA an invaluable tool for reconstructing phylogenetic histories, allowing us to trace individual lineages and facilitate comparisons within populations and across distantly related species.

In marine ecosystems, species such as the jack silverside (Atherinopsis californiensis), commonly known as ‘jacksmelt’, illustrate the application of mitochondrial genetic markers. A. Californiensis, a pelagic schooling fish found along the Pacific coast from Yaquina Bay, Oregon to Baja California Sur, Mexico, is known for its omnivorous diet, which enables it to thrive in diverse habitats ranging from sand beaches to estuaries and kelp forests. Its nearshore distribution makes it a frequent target for recreational anglers, highlighting the practical importance of mitochondrial genetics in understanding and managing marine biodiversity. eDNA is another analysis that enhances the potential for understanding and managing marine biodiversity. Environmental DNA (eDNA) refers to the genetic material released by organisms into their environment, like bodies of water, where it can be sampled and analyzed to detect the presence of species without directly observing them. eDNA studies can provide valuable insights into the species’ distribution, abundance, and habitat preferences, aiding in conservation efforts and management strategies.

This pipeline will provide a way to assemble a complete and annotated mitogenome from Illumina sequencing reads. The main goal is building a pipeline that is user friendly and serves as a step by step tutorial for assembling and annotating fish mitogenomes using the methods of [Shew and Lima 2022](https://www.tandfonline.com/doi/full/10.1080/23802359.2022.2158047). The ultimate long-term goal is to create a database of annotated fish mitogenomes to reference when conducting eDNA studies. However, for this project the main focus is creating a reproducible tutorial for generating mitogenomes of various fish species, which can provide a foundation for future assessments to fill data gaps on population structure, genetic diversity, and overall biodiversity of these fish species.

### References 
Shew J., & Lema, S. (2022). Mitochondrial genome of the jack silverside, _Atherinopsis californiensis_ (Atherinopsidae, Atheriniformes), a nearshore fish of the California Current Ecosystem  [https://doi.org/10.1080/23802359.2022.2158047](https://doi.org/10.1080/23802359.2022.2158047)

National Oceanic and Atmospheric Administration (NOAA). (n.d.). eDNA (Environmental DNA). [https://oceanexplorer.noaa.gov/technology/edna/edna.html](https://oceanexplorer.noaa.gov/technology/edna/edna.html)

[Monsanto et al (2022)](https://www.nature.com/articles/s41598-022-18407-1#:~:text=It%20is%20now%20widely%20accepted,%2C16%2C17%2C25.)

[Duchêne et al (2011)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3206919/)

[Ladoukakis and Zouros (2017)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5282644/)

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
     * Don’t need to create mitogenome database for eDNA studies, just generate mitogenome assembly and annotation in a structure that can easily be added to a database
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

![Mitogenome](C:\Users\rozag\Downloads\Mitogenome.png)
![Mitogenome (6)](https://github.com/rozgaw/MitogenomeAssemblyPipeline/assets/160544471/9563c3f7-e39a-4aaa-aded-7f1967922bef)

### Importance of Tasks:
1. __Create a clear, step by step tutorial of fish mitogenome assembly from raw illumina sequencing reads that can be easily replicated.__
2. Look into other python, R, or command line based tools that can generate the same outputs to help create a more seamless pipeline with less web based or application based tools.
3. Look into possible analysis and visualizations of generated annotated fish mitogenomes.

## Milestones 

<img width="599" alt="Milestones" src="https://github.com/rozgaw/MitogenomeAssemblyPipeline/assets/160544471/16f780bc-efad-48e6-808e-87c0494355cf">