### **AGAMEMNON v0.1.0 - User case**

<br/>

For this tutorial, we will be analyzing a subset of the Feng _et al._ (nat. comms, 2015) dataset. The dataset comprises colorectal cancer, advanced adenoma and healthy control samples. We will use 4 colorectal cancer and 4 healthy control paired-end samples.

<br/>

To download the samples, you can use the Linux command wget and the appropriate EBI ftp links as follows:

`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688505/ERR688505_1.fastq.gz`
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688505/ERR688505_2.fastq.gz`
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688513/ERR688513_1.fastq.gz`
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688513/ERR688513_2.fastq.gz`
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688517/ERR688517_1.fastq.gz`
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688517/ERR688517_2.fastq.gz`
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688534/ERR688534_1.fastq.gz`
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688534/ERR688534_2.fastq.gz`
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688528/ERR688528_1.fastq.gz`
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688528/ERR688528_2.fastq.gz`
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688529/ERR688529_1.fastq.gz`
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688529/ERR688529_2.fastq.gz`
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688530/ERR688530_1.fastq.gz`
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688530/ERR688530_2.fastq.gz`
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688506/ERR688506_1.fastq.gz`
`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR688/ERR688506/ERR688506_2.fastq.gz`

Alternatively, you can put the above ftp links in a text file (e.g., links.txt) and run the following command:

`wget -i links.txt`

