# Design Doc 
## Overview 

### References 

## Context 
Mitochondrial genomes are integral to understanding biological diversity and evolution. By studying mitochondrial genomes more extensively, we can obtain valuable insights into various biological processes. In the context of our project, there are studies that have assembled mitogenomes, but there is no general method for assembly that works for any fish species. To remedy this issue, this pipeline will create a subset of reads from SRA fastq files to only include those in the mitochondrial genome for mitogenome assembly. Once the mitogenome is assembled, the genes are also annotated. Therefore, the complete mitochondrial genome can be used for biodiversity assessments in different ecosystems. Such data can provide insight into evolutionary relationships and history and can be used for further analysis of building phylogenetic trees as well as other downstream applications.

## Goals
* Goals: 
* * Develop a tutorial to conduct mitogenome assembly from Illumina reads and annotate the assembled mitogenome.
* * Make pipeline easily modifiable for other fish species
* * Make pipeline instructions clear for easy reproducibility and modifications
* Non-Goals:
* * Don’t need to run this analysis on another dataset
* * Do not need to build phylogenetic tree
* * Don’t need to create mitogenome database for eDNA studies, just generate mitogenome assembly and annotation in a structure that can * * * easily be added to a database
* * Don’t need to generate mitogenome map or visualization, but can if time permits



## Proposed Solution 

## Milestones 
