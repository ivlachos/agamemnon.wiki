## BUILDING AN INDEX

The first step before start quantifying microbial abundances in NGS samples, is to build an index using the reference genomes of interest.

To build an index, you need a multi-FASTA file containing microbial/viral genomes.

**NOTE:** The headers of the FASTA file need to start with the NCBI Accession Number followed by anything else.

For example: <br/>
`>NC_013791.2 Bacillus pseudofirmus OF4, complete genome`<br/>
`>NC_004061.1 Buchnera aphidicola str. Sg (Schizaphis graminum), complete genome`<br/>
`>NC_002977.6 Methylococcus capsulatus str. Bath, complete genome`<br/>

The headers above, are all valid!

We also offer a set of ready-to-use microbial references (see papers Methods for further details)!

To start building an index, navigate to the ../binaries/pufferfish/ directory and run the following command:

`./pufferfish index -r <reference.fasta> -o <output_directory> -p <num_of_threads>`

Were <reference.fasta> is a multi-FASTA file containing microbial/viral genomes, <output_directory> is the output directory and <num_of_threads> the number of threads to be allocated to Pufferfish.

For additional indexing options (i.e k-mer size (default = 31)) simply run:

`./pufferfish index`

***

## QUANTIFYING MICROBIAL ABUNDANCES

In order to quantify the abundances of microbial genomes using AGAMEMNON, you first need to fill the parameters of a configuration file (config.yml).

The parameters of the config.yml file, are listed below: <br/>

| Parameters | Description |
| :--- | :--- |
| BINARIES | Binary folder directory (default: ../agamemnon/binaries) - do not edit |
| CONFIG_DIR | A directory used internally by snakemake (default: ".") - do not edit |
| CONTROL_INDEX | Directory of the HISAT2 control index (i.e. spikeIn sequences, phix etc. - default: NA) |
| HOST_INDEX | Directory of the HISAT2 host index, i.e. human, mouse etc. |
| INDEX_FASTQ | Directory of the index fastq file (for single-cell samples only) |
| PUFFERFISH_INDEX | Directory of the pufferfish index |
| RESULTS | Directory to write the results |
| SAMPLES_DIR | Directory of NGS samples |
| SCRIPTS | Directory of scripts (default: ../agamemnon/scripts) - do not edit |
| TAXONOMY_FILE | Directory of the NCBI taxonomy files (default: ../agamemnon/Taxonomy) - do not edit |
| ALGORITHM | Default: agamemnon - do not edit |
| CLEAR_ALL | Whether to clear everything except quantification results ("True") or not ("False") - default: "True" |
| FILES_EXT | Samples files extension, i.e. .fq, .fastq etc - (default: ".fq") |
| HOST_SAM | Whether to keep the SAM files produced by aligning reads with HISAT2 against host's genome/transcriptome ("True") or not ("False") - (default: "False") |
| MODE | Mode in which AGAMEMNON will be executed (1 or 2) - (default: 1)  |
| STRATEGY | "PE" for paired-end samples or "SE" for single-end samples - (default: PE) |
| TYPE | RNA or DNA host-specific samples, if DNA is selected, HISAT2 will be executed with the parameter --no-spliced-alignment (default: RNA) |
| MEM_MB | Default: 1 - (do not edit) |
| TPS | Number of threads to be used **per sample** - default: 8 |</br>


