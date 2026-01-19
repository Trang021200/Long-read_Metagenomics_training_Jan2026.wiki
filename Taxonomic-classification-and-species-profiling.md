Taxonomic profiling of long-read metagenomic data was performed using a **complementary assembly-based** and **genome-resolved** approach to distinguish species presence from species abundance. To assess which taxa were present in each sample, raw reads or contigs were classified using [Kraken2](https://github.com/DerrickWood/kraken2), a k-mer–based classifier that provides sensitive detection of bacterial taxa, including low-abundance organisms that may not assemble into genomes. However, because Kraken2 assigns taxonomy independently at the read level and does not account for genome completeness, genome length, or shared sequence content among closely related taxa, its results were interpreted qualitatively and not used for quantitative or genome-resolved species identification (the abundance might be inflated).

To obtain quantitative, genome-resolved species identification, metagenome-assembled genomes (MAGs) passing completeness and contamination thresholds were taxonomically classified using [GTDB-Tk](https://ecogenomics.github.io/GTDBTk/index.html), which assigns standardized taxonomy based on phylogenetic placement of conserved marker genes within the Genome Taxonomy Database (GTDB) and defines species using genome-wide average nucleotide identity. Species abundance was subsequently inferred from read coverage of MAGs, providing conservative, genome-normalized abundance estimates for reconstructed species.

In this framework, Kraken2 was used to characterize species presence and overall taxonomic diversity, while GTDB-Tk–classified MAGs were used for quantitative, genome-resolved species identification and abundance estimation.

## Kraken2 

We will create an environment for Kraken2. As Kraken2 examines the k-mers within a query sequence by mapping them against a certain database, we need to (1) install the software and (2) download/build the database. In this workshop, we will use the [pre-indexed Standard-16 database](https://benlangmead.github.io/aws-indexes/k2) (thanks to the authors of Kraken2). I already downloaded the database - the path is `/home/trangntq/data/Kraken2_sd_16gb` 

```bash
#Short syntax for creating an environment and downloading software in that environment 
mamba create -n Kraken2 -c conda-forge -c bioconda kraken2

#If you want to download the index yourself, or a different database 
#wget https://genome-idx.s3.amazonaws.com/kraken/k2_standard_16_GB_20251015.tar.gz 
#tar -xvzf k2_standard_16_GB_20251015.tar.gz

#Run the software
kraken2 --db /home/trangntq/data/Kraken_sd_16gb {path.to.fasta} --output {path.to.output.file.txt} --report {path.to.output.report.txt} --threads 12
```













