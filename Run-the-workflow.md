## 3 Running the workflow in Geneious

We provide a test data set to validate the workflows. They are 18 fastq (Accession PRJNA1048178) files of different SARS-S-CoV-2 lineages. The data is available at [NCBI](https://www.ncbi.nlm.nih.gov/sra/PRJNA1048178).

### 3.1 Run the workflow

Import the FASTQ file(s) that are to be analysed into Geneious. One way to do this is to click “Add”, followed by  “Import Files…” or “Import Folder…” and choose the FASTQ file(s). The imported files should then be visible in the left-hand panel in Geneious.

Select the FASTQ file(s) to analyse. Then proceed to **Tools > Workflows > “name of the workflow”** and press **OK**.

### 3.2 Output data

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