## Software installation

We will create a conda environment `Metagenomic_reads_processing` for (1) reads quality control, (2) removal of the human genome, and (3) assembly. For the sake of consistency and reproducibility, we will use a specific version for every tool. Please feel free to install the most recent version if you'd like to implement this workflow for your data.

```bash
#Create the environment
mamba create -n Metagenomic_reads_processing 

#Activate the environment
mamba activate Metagenomic_reads_processing

#For quality control, install NanoPlot v1.46.2
mamba install -c conda-forge -c bioconda nanoplot=1.46.2

#For the removal of the human genome, install ncbi-datasets-cli, minimap2 v2.30-r1287, and samtools v1.23
mamba install -c conda-forge -c bioconda ncbi-datasets-cli
mamba install -c conda-forge -c bioconda minimap2=2.30
mamba install -c conda-forge -c bioconda samtools=1.23

#For the assembly of the reads and assembly polishing, install flye v2.9.6 and medaka v2.2.0
mamba install -c conda-forge -c bioconda flye=2.9.6
mamba install -c conda-forge -c nanoporetech -c bioconda medaka=2.2.0
```

## Removal of the human genome

Human reads are a key contaminant in microbial metagenomics; therefore, they need to be removed before we proceed with any downstream analysis. Each sample will be aligned to the complete [human genome GRCh38.p14](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000001405.40/). Alignments (mapped regions) that are flagged as primary alignments (ones with the best-scoring alignment chain) will be removed from the reads.

```bash
#Download the human genome GRCh38.p14
datasets download genome accession GCF_000001405.40 --include genome

minimap2 -x map-ont -t {threads} -a {HumanGenome.fa} {Sample.RawReads.fastq} > {Sample.human.alignment.sam}
```

Now you have the alignment in `.sam` format. Let's inspect the alignment's statistics...

```bash
samtools stats {Sample.human.alignment.sam} > {Sample.human.alignment.stats}
```

...And remove the aligned reads 

```bash
samtools fastq --threads {threads} -T '*' -n -f4 Sample.human.alignment.sam > {Reads.WoH.fastq}
```

Voila! Now we have human-free reads.

## Reads QC 

Quality control of long-read sequences is conducted using [NanoPlot](https://github.com/wdecoster/NanoPlot)

```bash 
#Run NanoPlot -h for a list of parameters

NanoPlot --fastq {path/to/sample.fastq} --outdir {path/to/sample/nanoplot/outdir} --prefix {prefix.outfiles} --tsv_stats --no_statics --minqual 10 --threads {threads}
```





