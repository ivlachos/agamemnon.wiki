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

