### Sample acquisition

For this tutorial, we will be analyzing a subset of the Feng _et al._ (Nat. Comms, 2015) dataset. The dataset comprises colorectal cancer, advanced adenoma and healthy control samples. We will use 4 colorectal cancer and 4 healthy control paired-end samples.

<br/>

To download the samples, you can use the Linux command wget and the appropriate EBI ftp links as follows:

`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688505/ERR688505_1.fastq.gz`<br/>
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688505/ERR688505_2.fastq.gz`<br/>
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688513/ERR688513_1.fastq.gz`<br/>
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688513/ERR688513_2.fastq.gz`<br/>
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688517/ERR688517_1.fastq.gz`<br/>
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688517/ERR688517_2.fastq.gz`<br/>
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688534/ERR688534_1.fastq.gz`<br/>
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688534/ERR688534_2.fastq.gz`<br/>
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688528/ERR688528_1.fastq.gz`<br/>
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688528/ERR688528_2.fastq.gz`<br/>
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688529/ERR688529_1.fastq.gz`<br/>
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688529/ERR688529_2.fastq.gz`<br/>
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688530/ERR688530_1.fastq.gz`<br/>
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688530/ERR688530_2.fastq.gz`<br/>
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688506/ERR688506_1.fastq.gz`<br/>
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688506/ERR688506_2.fastq.gz`

Alternatively, you can put the above ftp links in a text file (e.g., links.txt) and run the following command:

`wget -i links.txt`

The wget command will download the files in the current working directory unless otherwise specified.

These samples are already pre-processed by the authors and thus, we will use them as they are. In any case, feel free to make additional quality-check and pre-processing using your favorite software.

Finally, we will put the samples under a common directory; you can put them in the directory of your choice but for the sake of this tutorial, let's call the (_**full**_) directory `/linux-os/data/tutorial_samples/`


***

### Microbial reference preparation

We will use the collection of complete representative and reference genomes from NCBI RefSeq database. To retrieve these genomes in FASTA format, you need to do the following:

1. Download the assembly_summary.txt file that provides information that can be used to identify a set of genome assemblies of interest, along with their FTP file paths in the RefSeq FTP:

`wget https://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/assembly_summary.txt`

2. Extract the ftp file paths for all latest, representative and reference bacterial genomes:

`awk -F "\t" '$12=="Complete Genome" && $11=="latest" && ($5 == "representative genome" || $5 == "reference genome") {print $20}' assembly_summary.txt > ftpdirpaths.txt`

3. Append the filename of interest (in our case _genomic.fna.gz), to each of the ftp links:

`awk 'BEGIN{FS=OFS="/";filesuffix="genomic.fna.gz"}{ftpdir=$0;asm=$10;file=asm"_"filesuffix;print ftpdir,file}' ftpdirpaths.txt > genomes_to_download.txt`

4. Create the folder "genomes" and download the genomes in there:

`mkdir genomes` <br/>
`cd genomes` <br/>
`wget -i genomes_to_download.txt`

5. Uncompress the individual genome files and create a multi-FASTA file comprising all downloaded genomes:

`gunzip *.gz` <br/>
`cat *.fna > microbial_reference.fa`

Optionally, to save some space, you can remove the individual .fna genome files and keep only the "microbial_reference.fa" file:

`rm *.fna`


***

### Building the index

Navigate to the /linux-os/methods/AGAMEMNON-v0.1.0/binaries/pufferfish/ directory and run the following command:

`./pufferfish index -r microbial_reference.fa -o /linux-os/puff_index -p 8`

With 8 threads (-p flag), the index building step will take less than an hour and it will consume < 40GB of RAM.


***

### Download NCBI taxonomy & Prepare auxiliary files for AGAMEMNON

Navigate to the /linux-os/methods/AGAMEMNON-v0.1.0/scripts/ directory and run the following command:

`bash taxonomy.sh microbial_reference.fa`


***

### Quantification of microbial abundances in the downloaded samples

Navigate to the /linux-os/methods/AGAMEMNON-v0.1.0/config/ directory and open the config.yml file with your favorite text editor.

Change the parameters into the following:

directories: <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;BINARIES: /linux-os/methods/AGAMEMNON-v0.1.0/binaries <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;CONFIG_DIR: . <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;CONTROL_INDEX: NA <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;HOST_INDEX: NA <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;INDEX_FASTQ: NA <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;PUFFERFISH_INDEX: /linux-os/puff_index <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;RESULTS: /linux-os/tutorial_results <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;SAMPLES_DIR: /linux-os/data/tutorial_samples <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;SCRIPTS: /linux-os/methods/AGAMEMNON-v0.1.0/scripts <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;TAXONOMY_FILE: /linux-os/methods/AGAMEMNON-v0.1.0/Taxonomy/ <br/>
parameters: <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;ALGORITHM: agamemnon <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;CLEAR_ALL: 'False' <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;FILES_EXT: .fastq.gz <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;HOST_SAM: 'False' <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;MODE: '1' <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;STRATEGY: PE <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;TYPE: DNA <br/>
resources: <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;MEM_MB: 1 <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;TPS: 8 <br/>

The TPS (threads per sample) parameter defines the number of threads per sample. You can set this value based on your resources. <br/>

After the completion of the config.yml file, navigate to /linux-os/methods/AGAMEMNON-v0.1.0/ directory and execute the following command:

`snakemake --snakefile AGAMEMNON --cores 24 --resources mem_mb=140000`

The command above will execute AGAMEMNON for the full list of our samples (4 carcinoma, 4 healthy controls) and will use 24 threads simultaneously. The "mem_mb" flag tells SNAKEMAKE that it can allocate up to 140GB of RAM (in total). Inside AGAMEMNON, the RAM required for each sample is estimated based on the index size. 

In our example, AGAMEMNON will need ~38 GB of RAM per sample. Given that we allocate 140GB in total and 24 cores (and 8 TPS), AGAMEMNON has the resources needed to analyze up to three samples in parallel. <br/>

Feel free to define TPS, --cores and mem_mb (in MBs) based on your resources! </br>

When the execution of AGAMEMNON is over, move to the "/linux-os/tutorial_results" directory and you will find nine folders. <br/>

Eight folders comprise results for each analyzed sample. One folder, named "final/all/", features the final abundance estimation file (i.e., a tab-delimited file with one microbial genome per line together with its full NCBI lineage and the estimated read counts) for each sample.

***

### Downstream analyses using AGAMEMNON's R-Shiny application

Before running the Shiny application, first we need to move the "final/all" folder comprising the final quantification results to the /linux-os/methods/AGAMEMNON-v0.1.0/shinyApp folder.

In addition, we need to have a text file containing the phenotype information for our samples.

The file must be named phenotypes.tab and needs to be a tab-delimited text file with the first column having the sample names and the rest of the columns having the phenotypic characteristics.

The header of the first column must have the name **External ID**.

NOTE: Sample names, are the file names inside the "/final/all" folder without the ".tab" extension!

For the sake of this tutorial, we will use the following phenotypes.tab file:

External.ID     Diagnosis<br/>
ERR688505	Carcinoma<br/>
ERR688513	Carcinoma<br/>
ERR688517	Carcinoma<br/>
ERR688534	Carcinoma<br/>
ERR688528	Control<br/>
ERR688529	Control<br/>
ERR688530	Control<br/>
ERR688506	Control<br/>

Copy/paste the above information inside a text file, make sure that columns in each line are delimited by a TAB character and save it with the name "phenotypes.tab"!

Μove the "phenotypes.tab" file inside the /linux-os/methods/AGAMEMNON-v0.1.0/shinyApp/phenoData directory.

Οpen a terminal and run the following command:

`R -e "shiny::runApp('/linux-os/methods/AGAMEMNON-v0.1.0/shinyApp', launch.browser=TRUE)"`

Alternatively, you can run the Shiny application using R Studio. Just open the /linux-os/methods/AGAMEMNON-v0.1.0/shinyApp/ui.R file with Rstudio and press the button "Run App" that appears in the top right corner.

<br/>