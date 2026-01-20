Author: Nguyen Thi Quynh Trang

Taxonomic profiling of long-read metagenomic data was performed using a **complementary assembly-based** and **genome-resolved** approach to distinguish species presence from species abundance. To assess which taxa were present in each sample, raw reads or contigs were classified using [Kraken2](https://github.com/DerrickWood/kraken2), a k-mer–based classifier that provides sensitive detection of bacterial taxa, including low-abundance organisms that may not assemble into genomes. However, because Kraken2 assigns taxonomy independently at the read level and does not account for genome completeness, genome length, or shared sequence content among closely related taxa, its results were interpreted qualitatively and not used for quantitative or genome-resolved species identification (the abundance might be inflated).

To obtain quantitative, genome-resolved species identification, metagenome-assembled genomes (MAGs) passing completeness and contamination thresholds were taxonomically classified using [GTDB-Tk](https://ecogenomics.github.io/GTDBTk/index.html), which assigns standardized taxonomy based on phylogenetic placement of conserved marker genes within the Genome Taxonomy Database (GTDB) and defines species using genome-wide average nucleotide identity. Species abundance was subsequently inferred from read coverage of MAGs, providing conservative, genome-normalized abundance estimates for reconstructed species.

In this framework, Kraken2 was used to characterize species presence and overall taxonomic diversity, while GTDB-Tk–classified MAGs were used for quantitative, genome-resolved species identification and abundance estimation.

# Taxonomic Classification

## Kraken2 

We will create an environment for Kraken2. As Kraken2 examines the k-mers within a query sequence by mapping them against a certain database, we need to (1) install the software and (2) download/build the database. In this workshop, we will use the [pre-indexed Standard-16 database](https://benlangmead.github.io/aws-indexes/k2) (thanks to the authors of Kraken2). I already downloaded the database - the path is `/home/trangntq/data/Kraken2_sd_16gb` 

```bash
#Short syntax for creating an environment and downloading software in that environment 
mamba create -n Kraken2 -c conda-forge -c bioconda kraken2 
pip install kraken-biom

#If you want to download the index yourself, or a different database 
#wget https://genome-idx.s3.amazonaws.com/kraken/k2_standard_16_GB_20251015.tar.gz 
#tar -xvzf k2_standard_16_GB_20251015.tar.gz

#Run the software
#Preload the database
#cp /home/trangntq/data/Kraken_sd_16gb /dev/shm -r
#vmtouch /dev/shm/Kraken2_sd_16gb/*.k2d

kraken2 --db /home/trangntq/data/Kraken2_sd_16gb {path.to.fasta} --output {path.to.output.file.txt} --report {path.to.output.report.txt} --threads 12 --memory-mapping

#Once you are done, remove Kraken2_sd_16gb from /dev/shm 
#rm Kraken2_sd_16gb /dev/shm/ -rf
```

## GTDB-Tk 
We will use GTDB-Tk to taxonomically classify the "clean bins" output from MAGScoT. Since the zipped database is around ~132Gb in size and the unzip process needs to be in the local storage, I already prepared the database in /home/trangntq/GTDB_db. We will use the [classify_wf](https://ecogenomics.github.io/GTDBTk/commands/classify_wf.html) command, which consists of four steps: `ani_screen`, `identify`, `align`, and `classify`. GTDB-Tk allows users to run each step individually or all subsequently in a single command `classify_wf`. GTDB-Tk will load the database to RAM, therefore, multiple users cannot run simultaneously. Moreover, constantly loading and unloading the database to RAM is deemed "unhealthy" (I am not sure of the consequences because I have not tried. If you want to, please discuss with the IT team and other users). That is why I have run the software for you. In the future, please plan the analysis accordingly so you only have to run it one time.

```bash
#To install the tool, please go to its documentation

gtdbtk classify_wf --genome_dir {all.bins.all.samples.dir} --out_dir {outdir} -x fasta --prefix Metagenomic_workshop_2026 --cpus 10 --force --tmpdir ~/gtdbtk_work
```

# Alpha Diversity

_Do the total number of microbes differ between samples?_

Alpha diversity measures the species richness (how many species?) and species abundance (how many of each? do we have many species of nearly equal abundance?) in a single sample. There are a few [statistical parameters](https://www.cd-genomics.com/microbioseq/the-use-and-types-of-alpha-diversity-metrics-in-microbial-ngs.html) used to indicate alpha diversity. We will discuss Chao1 and the Shannon diversity index in this workshop.

## Species diversity/abundance 
There are multiple approaches for measuring species abundance in a metagenomic sample, depending on the methods of sequencing and taxonomic classification. There are [two types of abundance](https://www.cd-genomics.com/resource-absolute-abundance-relative-abundance.html): 

1. Absolute abundance: the actual count of microorganisms

2. Relative abundance: the proportional relationship between different microorganisms within a sample

For example, given a sample of 400000 bacterial cells, there are 100000 being species A, 100000 being species B, and 200000 being species C. The absolute abundance of species A, B, and C is 100000, 100000, and 200000, respectively. The relative abundance of species A, B, and C is 100000/400000 (=25%), 100000/400000 (=25%), and 200000/400000 (=50%), respectively. 

Using cell-count to measure abundance is straightforward. However, sequencing does not give us cell count. Instead, we have counts of reads. Reads are assembled into contigs, which are then separated and clustered into bins (potentially each bin is a species).  Let's say we managed to assemble a single contig that represents the genome A. Intuitively, if species A is more abundant, you would expect more reads coming from that species, giving its contig higher coverage (more reads mapped to the contigs). That is how we are going to quantify the abundance of an ONT metagenomic sample - by mapping the raw reads to the MAGs (or bins) and getting the coverage of each. However, having more reads mapped to the genome does not necessarily mean having higher abundance. Given two species of the same abundance but with significantly different genome sizes (one is half of the other), and the read lengths are similar (equal extraction and sequencing), could you approximate the difference in the number of reads mapped to each genome? 

Fortunately, there are tools that (1) map reads to MAGs, (2) calculate coverage, (3) convert coverage to absolute and relative abundance, with normalization of the genome size. In this workshop, we will use [CoverM](https://github.com/wwood/CoverM).

```bash

#Activate your metagenomic binning environment and install coverM
mamba install -c conda-forge -c bioconda coverm

#Run the software 
coverm genome --single {Human.removed.reads} --genome-fasta-directory {dir.to.MAGScoT.clean.bins} --genome-fasta-extension fasta --mapper minimap2-ont -m mean relative_abundance -o {output.file} -t {threads}
```

In the output file, you will see two columns: (1) Mean abundance - genome-size normalized abundance, and (2) [Relative abundance](https://academic.oup.com/bioinformatics/article/41/4/btaf147/8107763?login=false#E1) for each bin. We will use both the mean and relative abundance for further statistical analysis. 

Now, if you link the taxonomic classification with the abundance, you have species abundance using MAGs. 

## Species richness 

Species richness deals with the question "How many different species are present in a microbial ecosystem?". Since MAGs are high-quality, contig-clustered genomes, we cannot resolve underrepresented species or incomplete genomes. For that reason, you could use both the MAGs and outputs of Kraken2 to calculate species richness.









