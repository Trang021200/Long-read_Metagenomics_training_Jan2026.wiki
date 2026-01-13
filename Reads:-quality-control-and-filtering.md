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

## Reads QC 

Quality control of long-read sequences is conducted using [NanoPlot](https://github.com/wdecoster/NanoPlot)

```bash 
#Run NanoPlot -h for a list of parameters

NanoPlot --fastq {path/to/sample.fastq} --outdir {path/to/sample/nanoplot/outdir} --prefix {prefix.outfiles} --tsv_stats --no_statics --minqual 10 --threads {threads}
```

Inspect the report.html file for 








