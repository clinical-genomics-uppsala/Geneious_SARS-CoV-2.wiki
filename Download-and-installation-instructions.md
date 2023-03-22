# 1 Introduction 

This is a workflow for [Geneious Prime](https://www.geneious.com/) that automates the bioinformatics analysis of SARS-CoV-2 genomes from Nanopore data. The workflow runs on FASTQ files and outputs SARS-CoV-2 consensus genome sequences. For instructions on how to perform basecalling on nanopore data and generate FASTQ files see [Nanopore's instructions.](https://nanoporetech.com/how-it-works/basecalling)

There are two workflows available, “SARS-CoV-2_Assembly_Basic” and “SARS-CoV-2_Assembly_WrapperPlugins”. 
- “SARS-CoV-2_Assembly_Basic” performs basic analysis including trimming, mapping, consensus generation and annotation. 
- “SARS-CoV-2_Assembly_WrapperPlugins” also includes pango-lineage assignment, using [pangolin](https://cov-lineages.org/) and clade assignment, mutations calling and quality checks using [Nextclade ](https://clades.nextstrain.org/) as plugins in the workflow. 

Both workflows can be used  with the [artic primers](https://github.com/artic-network/artic-ncov2019) and [midnight primers](https://academic.oup.com/biomethods/article/5/1/bpaa014/5873518). The workflows are designed to work on Windows, Linux and Mac OS.

# 2 Files, Software & Set-up


## 2.1 Software requirements


Software requirements are presented in Table 1. Some software is required regardless of workflow, while some software is only required for “SARS-CoV-2_Assembly_WrapperPlugins”.


_Table 1. A list of software required for a functioning workflow._

| Software       | Link          | Required for                       |
|----------------|---------------|------------------------------------|
| Geneious Prime | [Geneious Prime](https://www.geneious.com/)  | *Both workflows                    |
| Python         | [python.org](https://www.python.org/)    | *Both workflows                    |
| Docker Desktop |               | SARS-CoV-2_Assembly_WrapperPlugins |
| Nextclade CLI  | [Nextclade-cli ](https://docs.nextstrain.org/projects/nextclade/en/stable/user/nextclade-cli.html) | SARS-CoV-2_Assembly_WrapperPlugins |

## 2.2 Setting up the workflows

### 2.2.1 Download the files from GitHub

 
Download the GitHub repository by pressing ‘<> Code’ and ‘Download ZIP’. 


Or use git clone:

    git clone https://github.com/clinical-genomics-uppsala/Geneious_SARS-CoV-2.git


### 2.2.2 Import data to Geneious

The workflow is designed to work with the structure presented in Figure X. At the folder overview at the left side, select **Local** (or select a subfolder of your choice). Press **Add > Import Folder…*** and select the folder "*SARS-CoV-2_public_workflows*" available in the folder downloaded from GitHub.