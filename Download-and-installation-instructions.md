#Geneious workflow for SARS-CoV-2 genome assembly - Download and installation instructions
##1 Introduction 
This is a workflow for [Geneious Prime](https://www.geneious.com/) that automates the bioinformatics analysis of SARS-CoV-2 genomes from Nanopore data. The workflow runs on FASTQ files and outputs SARS-CoV-2 consensus genome sequences. For instructions on how to perform basecalling on Nanopore data and generate FASTQ files see [Nanopore's instructions](https://nanoporetech.com/how-it-works/basecalling).

There are two workflows available:
* _“SARS-CoV-2⎽Assembly_Basic”_ performs basic analysis including trimming, mapping, consensus generation and annotation. 
* _“SARS-CoV-2⎽Assembly⎽WrapperPlugins”_ also includes pango-lineage assignment, using pangolin [(O’Toole et al., 2021)](https://www.zotero.org/google-docs/?UEZ3h6) and clade assignment, mutation calling and quality checks using Nextclade [(Hadfield et al., 2018)](https://www.zotero.org/google-docs/?DnxUvJ) as wrapper plugins in the workflow. 

Both workflows can be used with the ARTIC primers [(Quick, 2020)](https://www.zotero.org/google-docs/?1gZxGZ) or midnight primers [(Freed et al., 2020)](https://www.zotero.org/google-docs/?AavMqD). The workflows are designed to work on Windows, Linux and Mac OS.



##2 Files, Software & Set-up

###2.1 Software requirements

Software requirements are presented in Table 1. Some software is required regardless of workflow, while some software is only required for “SARS-CoV-2⎽Assembly⎽WrapperPlugins”.

_Table 1. A list of software required for a functioning workflow._

| Software   	| Link                                                                                          	| Operating System   	| Workflow                       	|
|----------------|---------------------------------------------------------------------------------------------------|------------------------|------------------------------------|
| Geneious Prime | [geneious.com](https://www.geneious.com/features/)                                            	| Windows, Linux, Mac OS | Both                           	|
| Python     	| [python.org](https://www.python.org/downloads/)                                               	| Windows, Linux, Mac OS | Both                           	|
| Docker Desktop | [docker.com](https://www.docker.com/products/docker-desktop/)                                 	| Windows            	| SARS-CoV-2⎽Assembly⎽WrapperPlugins |
| Nextclade CLI  | [Nextclade-cli](https://docs.nextstrain.org/projects/nextclade/en/stable/user/nextclade-cli.html) | Windows, Linux, Mac OS | SARS-CoV-2⎽Assembly⎽WrapperPlugins |

###2.2 Setting up the workflows

####2.2.1 Download the files from GitHub 

Download the GitHub repository by pressing ‘<> Code’ and ‘Download ZIP’

Or use git clone:

```
git clone https://github.com/clinical-genomics-uppsala/Geneious_SARS-CoV-2.git
```

####2.2.2 Import data to Geneious

The workflow is designed to work with the folder structure presented in Figure 1. At the left side panel in Geneious Prime, select Local (or select a subfolder of your choice). Press **Add > Import Folder…** and select the folder “SARS-CoV-2⎽public⎽workflows” in the folder downloaded from GitHub.

![](https://github.com/clinical-genomics-uppsala/Geneious_SARS-CoV-2/blob/main/Images/Workflow%20instructions.png)

_Figure 1. An illustration on what the folder structure will look like when imported into Geneious._

####2.2.3 Import the workflow to Geneious

**Select Tools > *Workflows > Manage Workflows…**

Click on **Import** and then select the .geneiousWorkflow file that you want to use, “SARS-CoV-2⎽Assembly⎽Basic” or “SARS-CoV-2⎽Assembly⎽WrapperPlugins”. Once imported, the workflow should appear at the bottom of the list of existing workflows.

Next ensure that the different steps of the workflow are linked to the files imported in section 2.2.2

Double-click on the workflow and the window “Edit Workflow” should appear (Figure 2). The steps that may need manual editing are:
* Trim using BBDuk
* Align/Assemble -> Map to Reference
* Annotate from Database (1)
* Annotate from Database (2)
* Export (last step)

![](https://github.com/clinical-genomics-uppsala/Geneious_SARS-CoV-2/blob/main/Images/workflow_basic.png)

_Figure 2. The steps that may require manual modifications have been highlighted. Note that “SARS-CoV-2⎽Assembly⎽WrapperPlugins” looks slightly different but contains the same steps that need the same type of modifications._

**Trim using BBDuk**

*Note: If your version of Geneious Prime is older than 2023.0, you may have to install BBDuk by downloading the [plugin from Geneious’s website](https://www.geneious.com/plugins/bbduk/), and add it to your Geneious Prime software.

Double-click “Trim using BBDuk”. In the window “Edit Trim using BBDuk”, select **Choose…** under **Trim Adapters > Adapters**. Select the folder “Primer⎽Sars-CoV-2⎽Artic” or “Primer⎽Sars-CoV-2⎽Midnight1200” depending on which set of primers you plan to use. Select **Apply & Close**.

![](https://github.com/clinical-genomics-uppsala/Geneious_SARS-CoV-2/blob/main/Images/trimming.png)

*Note: If you plan to use both sets of primers and don’t want to manually select the primers set everytime you switch between them, it is possible to create two workflows where each workflow has selected one set of primers each. One way to do this is to go to **Manage Workflows**, select the imported workflow and click **Copy**. You can edit the name of the copied workflow and choose a different set of primers for this workflow.

**Align/Assemble -> Map to Reference**

The alignment step uses Minimap2. If it is not already installed, go to Tools -> Plugins and under “Available plugins”, the plugin named Minimap should be available for installation. It is also possible to download and install Minimap into Geneious Prime at [geneious.com/plugins/minimap2](https://www.geneious.com/plugins/minimap2/).
Double-click “Align/Assemble -> Map to Reference”. Ensure that the reference sequence has been selected. If it says automatic, select **Choose…** and add the reference sequence _NC⎽045512.fasta._ Ensure that under “Method”, the “Mapper:” has Minimap2 selected.  Select **Apply & Close**.

![](https://github.com/clinical-genomics-uppsala/Geneious_SARS-CoV-2/blob/main/Images/mapper.png)

**Annotate from Database (1)**

Double-click the first out of the two steps called “Annotate from Database”. In the window “Edit Annotate from Database”, click on **Reference Features** (located right of **Source:**). Go to the folder _Annotation⎽Features_ and select the subfolder _Common mutations_. Select **Apply & Close**.

![](https://github.com/clinical-genomics-uppsala/Geneious_SARS-CoV-2/blob/main/Images/commonMutations.png)

**Annotate from Database (2)**

Double-click the second out of the two steps called “Annotate from Database”. In the window “Edit Annotate from Database”, click on **Reference Features** (located right of **Source:**). Go to the folder _Annotation⎽Features_ and select the subfolder _Mutations of interest_. Select **Apply & Close**.
![](https://github.com/clinical-genomics-uppsala/Geneious_SARS-CoV-2/blob/main/Images/mutationsOfInterest.png)

**Use your own annotation features**

It is possible to use your own annotation features and select those instead for the annotation step. If you are only using one folder with annotation features, you can delete one annotation step from the workflow (select the step and press “Delete step”).

**Export (last step)**

Double click the step “Export” located at the end of the workflow. Select **Browse** next to the option **Export to Folder**. Select a folder on your computer where you want your final results of the workflow to be located. Select **Apply & Close**.

![](https://github.com/clinical-genomics-uppsala/Geneious_SARS-CoV-2/blob/main/Images/exportFolder.png)

###2.3 Add the plugins for the “SARS-CoV-2⎽Assembly⎽WrapperPlugins.geneiousWorkflow”

If you are using the basic workflow (_SARS-CoV-2⎽Assembly⎽Basic.geneiousWorkflow_), you can skip ahead to section “3 Running the workflow in Geneious”.

If you want to use the workflow called “SARS-CoV-2⎽Assembly⎽WrapperPlugins.geneiousWorkflow” some additional steps are necessary.

####2.3.1 Import the plugins to Geneious

The plugins with installation instructions are available at these Github repositories:

* [pangolin](https://github.com/clinical-genomics-uppsala/Geneious_pangolin_wrapper)
* [Nextclade](https://github.com/clinical-genomics-uppsala/Geneious_Nextclade_wrapper)

Select the relevant plugins depending on your operating system. Ensure that the plugins are successfully imported into Geneious. They should be visible under **Tools**.

####2.3.2 Add the plugins to the workflow

Select **Tools > Workflows > Manage Workflows…**

Double-click the workflow _“SARS-CoV-2⎽Assembly⎽WrapperPlugins.geneiousWorkflow”_.


Select the step that’s below to where the plugin should be (Figure 3) and press **+ Add Step**.

The plugins can be found if selecting **Add Operation (from x available)...**

The two plugin steps should now be located in the correct part of the workflow (Figure 3). If the steps are positioned in the wrong order, you can drag them to the correct position.

![](https://github.com/clinical-genomics-uppsala/Geneious_SARS-CoV-2/blob/main/Images/workflow_plugins.png)

_Figure 3. A screenshot of the Editing mode of “SARS-CoV-2⎽Assembly⎽WrapperPlugins.geneiousWorkflow”. The locations of the plugin steps have been highlighted._

The plugins have some user options that need to be specified. This is done by double clicking the plugin step and a new box will be displayed. 

**For the pangolin plugin:**

**Docker path:** The path to docker executable.

**Geneious data path:** Set this path to the folder _transient_ in your local Geneious directory.

![](https://github.com/clinical-genomics-uppsala/Geneious_SARS-CoV-2/blob/main/Images/pangolinPaths.png)

**For the Nextclade plugin:**

**Nextclade path:** The path to where nextclade (or nextclade.exe on Windows) is located on your system. 

**Path for output files:** This is a path of your choice, where you’d like the Nextclade output files to be located.

![](https://github.com/clinical-genomics-uppsala/Geneious_SARS-CoV-2/blob/main/Images/nextcladePaths.png)

**Export**

Finally, a folder where to export the reports from the two plugins should be specified. Two positions under the pangolin step, there is a step called “Export”. Double click on it. In the window “Edit Export”, go to the line “Export to Folder” and select **Browse** to specify the output folder of your results. Repeat the same procedure with the step “Export”, located two positions under the Nextclade step.

##3 Running the workflow in Geneious

###3.1 Run the workflow

Import the FASTQ file(s) that are to be analysed into Geneious. One way to do this is to click “Add”, followed by  “Import Files…” or “Import Folder…” and choose the FASTQ file(s). The imported files should then be visible in the left-hand panel in Geneious.

Select the FASTQ file(s) to analyse. Then proceed to **Tools > Workflows > “name of the workflow”** and press **OK**.

###3.2 Output data

Once the workflow has completed running, new output files should have been generated. 

Subfolders have now been created from where the input FASTQ-files were located:


* Read Mappings
* Consensus
* Reports (only for the wrapper plugins workflow)

The consensus file(s) in fasta-format will also have been exported to the folder selected in the Export step of the workflow.

For the _“SARS-CoV-2⎽Assembly⎽WrapperPlugins.geneiousWorkflow”_, there should also be:

* X Sequences Pangolin.txt
* X Sequences Nextclade.txt
* a folder called “nextclade⎽analysis⎽<today’s date> containing Nextclade’s output files according to [Nextclade's output files](https://docs.nextstrain.org/projects/nextclade/en/stable/user/output-files.html).

##References
 
[Freed, N.E. et al. (2020) ‘Rapid and inexpensive whole-genome sequencing of SARS-CoV-2 using 1200 bp tiled amplicons and Oxford Nanopore Rapid Barcoding’, Biology Methods & Protocols, 5(1), p. bpaa014. Available at: https://doi.org/10.1093/biomethods/bpaa014.](https://www.zotero.org/google-docs/?EPxxEd)
[Hadfield, J. et al. (2018) ‘Nextstrain: real-time tracking of pathogen evolution’, Bioinformatics (Oxford, England), 34(23), pp. 4121–4123. Available at: https://doi.org/10.1093/bioinformatics/bty407.](https://www.zotero.org/google-docs/?EPxxEd)
[O’Toole, Á. et al. (2021) ‘Assignment of epidemiological lineages in an emerging pandemic using the pangolin tool’, Virus Evolution, 7(2), p. veab064. Available at: https://doi.org/10.1093/ve/veab064.](https://www.zotero.org/google-docs/?EPxxEd)
[Quick, J. (2020) ‘nCoV-2019 sequencing protocol v3 (LoCost)’. Available at: https://www.protocols.io/view/ncov-2019-sequencing-protocol-v3-locost-bh42j8ye (Accessed: 29 March 2023).](https://www.zotero.org/google-docs/?EPxxEd)