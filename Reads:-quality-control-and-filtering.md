Author: Nguyen Thi Quynh Trang

## Software installation

We will create a conda environment `Metagenomic_reads_processing` for (1) reads quality control, (2) removal of the human genome, and (3) assembly. For the sake of consistency and reproducibility, we will use a specific version for every tool. Please feel free to install the most recent version if you'd like to implement this workflow for your data.

Please go to [Hardware and Software setup](https://github.com/Trang021200/Long-read_Metagenomics_training_Jan2026/wiki/Hardware-and-Software-setup#software) section for the list of software used.

```bash
#Create the environment
mamba create -n Metagenomic_reads_processing python=3.11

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
mamba install -c conda-forge -c nanoporetech -c bioconda medaka

#For assembly quality control, install quast v5.3.0
mamba install -c conda-forge -c bioconda quast=5.3.0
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

NanoPlot --fastq {path/to/Reads.WoH.fastq} --outdir {path/to/sample/nanoplot/outdir} --prefix {prefix.outfiles} --tsv_stats --no_static --minqual 10 --threads {threads}
```

## Assembly 

Reads will be assembled using flye in `--meta` mode

```bash
flye --nano-hq {path/to/Reads.WoH.fastq} --out-dir {path/to/assembly/outdir} --meta --threads {threads} -i 2
``` 

As the reads were basecalled using the [sup](https://software-docs.nanoporetech.com/dorado/latest/models/list/) model, we will do only one round of polishing using medaka 

```bash
medaka_consensus -i {path/to/Reads.WoH.fastq} -d {path/to/Flye.assembly} -o {medaka.output} -m r1041_e82_400bps_sup_v5.2.0 -t 12

#If you are unsure of the basecalling model, run the following command to retrieve the model's name
medaka tools resolve_model --auto-model consensus {path/to/basecalling.bam}
```

Once the polished assembly is finished, we will inspect its statistics, including number of contigs, N50, genome size, etc.

```bash
quast {folder/to/assemblies} --output-dir {path/to/outdir} --threads {threads} 
```

In principle, we need to remove "bad" contigs, which are believed to interfere with the analysis. However, there has been no consensus on what a "bad" contig is. It is truly up to you, your research question, and your analysis style. For this workshop, we will discard contigs that are shorter than 1000 bases.

```bash
mamba install -c conda-forge -c bioconda seqkit

seqkit seq -m 1000 {polish.fasta} > {filtered.fasta}
```

Now we have a polished and filtered assembly file for subsequent analyses. Next step: Binning.

## Literature review 
Trigodet, F., Sachdeva, R., Banfield, J.F. et al. [Troubleshooting common errors in assemblies of long-read metagenomes](https://www.nature.com/articles/s41587-025-02971-8). Nat Biotechnol (2026). https://doi.org/10.1038/s41587-025-02971-8


