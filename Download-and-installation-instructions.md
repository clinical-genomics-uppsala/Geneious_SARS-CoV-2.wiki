## 1 Introduction 

This is a workflow for [Geneious Prime](https://www.geneious.com/) that automates the bioinformatics analysis of SARS-CoV-2 genomes from Nanopore data. The workflow runs on FASTQ files and outputs SARS-CoV-2 consensus genome sequences. For instructions on how to perform basecalling on nanopore data and generate FASTQ files see [Nanopore's instructions.](https://nanoporetech.com/how-it-works/basecalling)

There are two workflows available, “SARS-CoV-2_Assembly_Basic” and “SARS-CoV-2_Assembly_WrapperPlugins”. 
- “SARS-CoV-2_Assembly_Basic” performs basic analysis including trimming, mapping, consensus generation and annotation. 
- “SARS-CoV-2_Assembly_WrapperPlugins” also includes pango-lineage assignment, using pangolin [(O’Toole et al., 2021)](https://www.zotero.org/google-docs/?UEZ3h6) and clade assignment, mutations calling and quality checks using Nextclade [(Hadfield et al., 2018)](https://www.zotero.org/google-docs/?DnxUvJ) as plugins in the workflow. 

Both workflows can be used  with the artic primers [(artic-ncov2019/primer_schemes/nCoV-2019/V3 at master · artic-network/artic-ncov2019, 2020)](https://www.zotero.org/google-docs/?3dJOWG) and midnight primers [(Freed et al., 2020)](https://www.zotero.org/google-docs/?AavMqD). The workflows are designed to work on Windows, Linux and Mac OS.