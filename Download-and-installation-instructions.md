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

The workflow is designed to work with the structure presented in Figure X. At the folder overview at the left side, select **Local** (or select a subfolder of your choice). Press **Add > Import Folder…** and select the folder "*SARS-CoV-2_public_workflows*" available in the folder downloaded from GitHub.


### 2.2.3 Import the workflow to Geneious


Select **Tools > Workflows > Manage Workflows…**


Click on **Import** and then select the *.geneiousWorkflow* file that you want to use, *“SARS-CoV-2_Assembly_Basic.geneiousWorkflow”* or *“SARS-CoV-2_Assembly_WrapperPlugins.geneiousWorkflow”*. Once imported, the workflow should appear at the bottom of the list of existing workflows.


Next ensure that the different steps of the workflow are linked to the files imported in section 2.2.2 

Double-click the workflow and the window *“Edit Workflow”* should appear (Figure 2). The steps that may need manual editing are:
* **Trim using BBDuk**
* **Alignment/Assembly -> Map to Reference**
* **Annotate from Database (1)**
* **Annotate from Database (2)**
* **Export (last step)**



**Trim using BBDuk**

Double-click **Trim using BBDuk**. In the window *“Edit Trim using BBDuk”*, select **Choose…** under **Trim Adapters > Adapters**. Select *“Primer Sars-CoV-2 Artic”* or *“Primer Sars-CoV-2 Midnight1200”* depending on which set of primers you plan to use. Select **Apply & Close**.

 
_Note: If you plan to use both sets of primers and don’t want to manually select the primers set each time you switch between them, it is possible to create two workflows where each workflow has selected one set of primers each. One way to do this is to go to “Manage Workflows”, select the imported workflow and click **Copy**. You can edit the name of the copied workflow and choose a different set of primers for this workflow._


**Alignment/Assembly -> Map to Reference**

Double-click **Alignment/Assembly -> Map to Reference**. Ensure that the reference sequence has been selected. If it says _automatic_, select **Choose…** and add the reference sequence _"NC_045512.fasta"_. Select **Apply & Close**.


**Annotate from Database (1)**

Double-click the first out of the two steps called *“Annotate from Database”*. In the window *“Edit Annotate from Database”*, click on **Reference Features** (located right of **Source:**). Go to the folder *“Annotation_Features”* and select the subfolder *“Common mutations”*. Select **Apply & Close**.


**Annotate from Database (2)**

Double-click the second out of the two steps called *“Annotate from Database”*. In the window *“Edit Annotate from Database”*, click on **Reference Features** (located right of **Source:**). Go to the folder *“Annotation_Features”* and select the subfolder *“Mutations of interest”*. Select **Apply & Close**.


**Export (last step)**

Double click the step **Export** located at the end of the workflow. Select **Browse** next to the option *“Export to Folder”*. Select a folder on your computer where you want your final results of the workflow to be located. Select **Apply & Close**.



## 2.3 Add the plugins for the “SARS-CoV-2_Assembly_WrapperPlugins.geneiousWorkflow”
If you are using the basic workflow without the pango-lineage assignment plugin (*SARS-CoV-2_Assembly_Basic.geneiousWorkflow*), you can skip ahead to section “3 Running the workflow in Geneious”.

If you want to use the workflow called *“SARS-CoV-2_Assembly_WrapperPlugins.geneiousWorkflow”* some additional steps are necessary.



### 2.3.1 Import the plugins to Geneious

The plugins with installation instructions are available at these repositories:

* [pangolin](https://github.com/clinical-genomics-uppsala/Geneious_pangolin_wrapper)  
* [Nextclade](https://github.com/clinical-genomics-uppsala/Geneious_Nextclade_wrapper)  

Select the relevant plugins depending on your operating system. Ensure that the plugins are successfully imported to Geneious. They should be visible under **Tools**.


### 2.3.2 Add the plugins to the workflow


Select **Tools > Workflows > Manage Workflows…**


Double-click the workflow *“SARS-CoV-2_Assembly_WrapperPlugins.geneiousWorkflow”*.


A box with all the steps of the workflow should be displayed.


Select the step that’s below to where the plugin should be (Figure X) and press **+ Add Step**.


The plugins can be found if selecting **Add Operation (from x available)...**


The two plugin steps should now be located in the correct part of the workflow (Figure X). If the steps are positioned in the wrong order, you can drag them to the correct position.


The plugins have some user options that need to be specified. This is done by double clicking on the plugin and a new box will be displayed. 

**For the pangolin plugin**
_**Docker path:**_ The path to docker installation source.
_**Geneious data path:**_ Set this path to the folder *“transient”* in your local Geneious directory.  E.g. _*D:\Geneious 2021.1 Data\transient*_

**For the Nextclade plugin**
_**Nextclade path:**_ The path to the Nextclade installation source.
_**Path for output files:**_ This is a path of your choice, where you’d like the Nextclade output files to be located.


Finally, a folder where to export the result files of the two plugins should be specified. Two positions under the pangolin step, there is a step called **Export**. Double click on it. In the window *“Edit Export”*, go to the line “Export to Folder” and select **Browse** to specify the output folder of your results. Repeat the same procedure with the step *“Export”*, located two positions under the Nextclade step.


# 3 Running the workflow in Geneious

## 3.1 Run the workflow

Select the FASTQ file(s) to analyse. Then proceed to **Tools > Workflows > _name of the workflow_**  and press **OK**.


## 3.2 Output data

Once the workflow has completed running, new output files should have been generated. 


Three subfolders have been created from where the input FASTQ-files were located:

* Read Mappings
* Consensus
* Reports (only plugin workflow)


The consensus file(s) in fasta-format will also have been exported to the folder selected in the workflow.


For the *“SARS-CoV-2_Assembly_WrapperPlugins.geneiousWorkflow”*, there should also be:

* X Sequences Pangolin.txt
* X Sequences Nextclade_final.tsv (Windows) or Nextclade_final.csv (linux/mac)
* a folder called *“nextclade_<today’s date>"* containing Nextclade’s output files according to [Nextclade’s output files](https://docs.nextstrain.org/projects/nextclade/en/stable/user/output-files.html).
