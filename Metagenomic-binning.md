Author: Nguyen Thi Quynh Trang

## Software installation

We will create a conda environment `Metagenomic_binning` for the installation of three binning tools (1) MetaDecoder, (2) SemiBin2, (3) Vamb, (4) MAGScoT

Please go to [Hardware and Software setup](https://github.com/Trang021200/Long-read_Metagenomics_training_Jan2026/wiki/Hardware-and-Software-setup#software) section for the list of software used.

```bash
#Create the environment
mamba create -n Metagenomic_binning python=3.12

#Activate the environment
mamba activate Metagenomic_binning

#Install binning tools
mamba install -c conda-forge -c bioconda metadecoder
mamba install -c conda-forge -c bioconda semibin
pip install vamb

#Install bin refinement tools 
mamba install -c conda-forge -c bioconda -c r r-base r-optparse r-dplyr r-readr r-funr r-digest hmmer prodigal parallel

cd $HOME
git clone https://github.com/ikmb/MAGScoT
#MAGScoT is installed in your home directory 

```

## Map the reads to contigs to get contigs coverage 

After mapping the reads to the contigs, we will remove reads with a quality score lower than 10. This is because reads with low quality scores are often noise and might inflate the coverage. Output is a `.bam` file, which is sorted by alignment coordinates

```bash
minimap2 -ax map-ont -t {threads} {filtered_assembly} {humand_removed_reads} | samtools view -h -F 3584 -q 10 -b - | samtools sort --threads {threads} -o {out.filter.sorted.bam}
```

## MetaDecoder 

There are three steps in MetaDecoder:

1. Generate a text file containing the coverage of each contig
2. Map single-copy marker genes to the assembly 
3. Cluster the contigs into bins

```bash
#Generate a coverage per contig text file
metadecoder coverage -b {filtered.sorted.bam} -o {out.coverage} --threads {threads}

#Map single-copy marker genes to the assembly
metadecoder seed -f {filtered.polished.assembly} -o {out.seed} --threads {threads}

#Cluster the contigs into bins 
metadecoder cluster -f {filtered.polished.assembly} -c {out.coverage} -s {out.seed} -o {cluster.outdir} --threads {threads}
```

## SemiBin2

SemiBin2, unlike MetaDecoder, encapsulates all steps in one command. We will use the easy binning mode. If you wish to try out different binning modes, consult SemiBin2's documentation

```bash
SemiBin2 single_easy_bin --environment human_gut --sequencing-type long_read -i {filtered.polished.fasta} -b {filtered.sorted.bam} -o {output} --tag-output {prefix} -t {threads}
```

## Vamb

Similar to SemiBin2, Vamb can be run in a single command

```bash
#Since Vamb is designed to run for multiple-sample binning, it will search for a folder containing all .bam files. Since we are running single-sample binning, you first need to create a folder containing only the bam file of this sample (if you already have one folder per bam file, you can skip this step)

vamb bin default --outdir {outdir} --fasta {assembly.fasta} --bamdir {folder_containing_bam} --minfasta 10000 -p 12
```

## MAGScoT: Bins refinement

MAGScoT is used for bin refinement. In brief, MAGScoT uses GTDBtk rel 207 (v2) marker genes to score completeness and contamination of metagenomic bins, to iteratively select the best metagenome-assembled genomes (MAGs) in a dataset. In addition, MAGScoT can merge overlapping metagenomic bins from multiple binning inputs and add these hybrid bins for scoring and refinement to the set of candidates MAGs

There are three main steps 

### Single Copy Marker identification

```bash 
prodigal -i {filtered.polished.assembly} -p meta -a {sample.out.translation.file.faa} -d {sample.out.mrna.file.ffn} -o {sample.out.gff3}

MAGScoT_folder="$HOME/MAGScoT"

hmmsearch -o {sample.hmm.tigr.out} --tblout {sample.hmm.tigr.hit.out} --noali --notextw --cut_nc --cpu 10 $MAGScoT_folder/hmm/gtdbtk_rel207_tigrfam.hmm {sample.out.translation.file.faa}

hmmsearch -o {sample.hmm.pfam.out} --tblout {sample.hmm.pfam.hit.out} --noali --notextw --cut_nc --cpu 10 $MAGScoT_folder/hmm/gtdbtk_rel207_Pfam-A.hmm {sample.out.translation.file.faa}

cat {sample.hmm.tigr.hit.out} | grep -v "^#" | awk '{print $1"\t"$3"\t"$5}' > sample.tigr
cat {sample.hmm.pfam.hit.out} | grep -v "^#" | awk '{print $1"\t"$4"\t"$5}' > sample.pfam
cat sample.pfam sample.tigr > sample.hmm
```

### Formatting of contig to bin file 

To extract bins and contigs information, run the script [`Contigs_to_bin_tsv.py`](https://github.com/Trang021200/Long-read_Metagenomics_training_Jan2026/blob/main/scripts/Contigs_to_bin_tsv.py) as following:

```bash 

Contigs_to_bin_tsv.py --path {Metadecoder.folder.to.bins} -o {Metadecoder_contigs_to_bin.tsv}

Contigs_to_bin_tsv.py --path {SemiBin2.folder.to.bins} -o {SemiBin2_contigs_to_bin.tsv}

Contigs_to_bin_tsv.py --path {Vamb.folder.to.bins} -o {Vamb_contigs_to_bin.tsv}

chmod -R 777 {Metadecoder_contigs_to_bin.tsv}
chmod -R 777 {SemiBin2_contigs_to_bin.tsv}
chmod -R 777 {Vamb_contigs_to_bin.tsv}

awk '{print $2"\t"$1"\tMetadecoder"}'  {Metadecoder_contigs_to_bin.tsv} > Sample.contigs_to_bin.tsv
awk '{print $2"\t"$1"\tSemiBin2"}'  {SemiBin2_contigs_to_bin.tsv} >> Sample.contigs_to_bin.tsv
awk '{print $2"\t"$1"\tVamb"}'  {Vamb_contigs_to_bin.tsv} >> Sample.contigs_to_bin.tsv
```

### Run MAGScoT
```bash
Rscript $MAGScoT_folder/MAGScoT.R -i Sample.contigs_to_bin.tsv --hmm sample.hmm

```

Output of MAGScot are (1)list of MAGScoT bins that correspond to the binning_tool and (2) list of MAGScoT bins and their corresponding contigs. Now we want to create a single .fasta file for each bin. You can run the [Split_bins2fasta.py](https://github.com/Trang021200/Long-read_Metagenomics_training_Jan2026/blob/main/scripts/Split_bins2fasta.py) 

```bash
Split_bins2fasta.py --assembly {filtered.polished.assembly} --map {MAGScoT.contigs2bins} --outdir {outdir}
```

## Bins evaluation

Bins quality is assessed using [Genomic Standard Consortium guideline](https://www.nature.com/articles/nbt.3893). In brief, the bins will fall into one the four categories:

1. High-quality bins: Completeness >95%, Contamination <5%, presence of the 23S, 16S, and 5S rRNA genes and at least 18 distinct tRNAs.
2. Near-complete bins: Completeness >95%, Contamination <5%
3. Medium-or-higher-quality bins: Completeness >50%, Contamination <10%

For that, we will screen for completeness, contamination, the number of rRNAs, and the number of tRNAs. First, we need to install the corresponding software:

```bash
#Create the environment
mamba create -n Metagenomic_binning_evaluation python=3.12

#Activate the environment
mamba activate Metagenomic_binning_evaluation

mamba install -c conda-forge -c bioconda checkm2
mamba install -c bioconda -c conda-forge barrnap 
mamba install -c biconda -c conda-forge trnascan-se 
```

Then we run the tools, one by one:

```bash 
#CheckM
CHECKM2DB=${your/checkm2/directory}
CHECKM2DB=/home/trangntq/databases/CheckM2_database
checkm2 predict --threads 10 --input {bin.folder.containing.fastas} --output-directory {output.folder} -x fasta --database_path $CHECKM2DB

#rRNA
for file in bins/MAGScoT_cleanbin_0000*.fasta; do echo $file; base=$(basename $file .fasta); barrnap $file --threads 10 > rRNA/${base}.barrnap.gff3; done

#tRNA
for file in bins/MAGScoT_cleanbin_0000*.fasta; do base=$(basename $file .fasta); tRNAscan-SE -B -o tRNA/${base}_tRNA.tsv --threads 10 $file; done
```

Now it is your turn to categorize the MAGScoT's clean bins to one of the above-mentioned categories.

## Literature review 
Han, H., Wang, Z. & Zhu, S. [Benchmarking metagenomic binning tools on real datasets across sequencing platforms and binning modes](https://www.nature.com/articles/s41467-025-57957-6#Sec18). Nat Commun 16, 2865 (2025). https://doi.org/10.1038/s41467-025-57957-6



