## Hardware and OS
### OS
([Copied from Ryan Wick's Perfect-bacterial-genome-tutorial](https://github.com/rrwick/Perfect-bacterial-genome-tutorial/wiki/Requirements))

_Regarding CPU type and OS, an x86 Linux machine will probably be easiest for software installation (generally true in bioinformatics). An older x86 Mac is also a good option. The tutorial is possible on newer Apple-silicon Macs, but some pieces of software will take troubleshooting to install – hopefully this will get easier as tools are updated with better Apple silicon support. I haven't tried this tutorial on Windows, but I presume that it would work via the [Windows Subsystem for Linux (WSL)](https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux)._

### Hardware
For this tutorial to proceed in the given timeframe, it is required to have minimum 10 CPU cores, 18 GB of RAM (Kraken2 is run using the [Standard-16](https://benlangmead.github.io/aws-indexes/k2) index), and 30 GB of storage. If you are practicing at home, please adjust the resources to match the size of your inputs. 

## Software 
Here is the list of command-line tools used in this workshop (to be updated):

* Read alignment: [minimap2](https://github.com/lh3/minimap2), [samtools](https://www.htslib.org/)
* Read QC: [NanoPlot](https://github.com/wdecoster/NanoPlot)
* De Novo assembler: [Flye](https://github.com/mikolmogorov/Flye) (used in this workshop), [nanoMDBG](https://github.com/GaetanBenoitDev/metaMDBG) (to be tested)
* Long-read polisher: [medaka](https://github.com/nanoporetech/medaka)
* Assembly QC and filtering: [quast](https://github.com/ablab/quast)
* Sequence file manipulation: [seqkit](https://bioinf.shenwei.me/seqkit/)
* Metagenomic binning: [MetaDecoder](https://github.com/liu-congcong/MetaDecoder), [SemiBin2](https://github.com/BigDataBiology/SemiBin), [vamb](https://github.com/RasmussenLab/vamb)
* Bin-refinement: [MAGScoT](https://github.com/ikmb/MAGScoT)
* Bin-evaluation: [CheckM2](https://github.com/chklovski/CheckM2)
* Detection of tRNA and rRNA: [pyaragorn](https://github.com/althonos/pyaragorn?tab=readme-ov-file), [barrnap](https://github.com/tseemann/barrnap)
* Taxonomic classification: [Kraken2](https://github.com/DerrickWood/kraken2), [GTDB-Tk](https://github.com/Ecogenomics/GTDBTk)
* MAGs abundance: [CoverM](https://github.com/wwood/CoverM)

Once again, I want to cite the words from [one of my teachers](https://github.com/rrwick):

_As every bioinformatician knows, installing software can often be the hardest part! I usually install tools in one of the following ways:_

* _Use a package/environment manager, e.g. [apt](https://ubuntu.com/server/docs/package-management) (Ubuntu), [Homebrew](https://brew.sh/) (Mac) or [conda](https://docs.conda.io/)/[Bioconda](https://bioconda.github.io/) (all platforms). This is an easy option, assuming your tool is available from that manager._
* _Download a pre-compiled binary. This is a great option if the tool provides a ready-to-use executable file appropriate for your OS and CPU. You can often find these in the 'Releases' section of the tool's GitHub page. I then copy the executable file to a location that's in my PATH environment variable (e.g. ~/.local/bin) so it's easy to run._
* _Build from source. This is sometimes hard, especially for tools with lots of dependencies. I usually only resort to this when the above options don't work or when I need the very latest version of a tool._

In this workshop, we will mostly use the first approach and a little bit of the second one. If you want to go far in bioinformatics, I recommend knowing all, so you won't limit your choices of tools (the world has already had enough impossible-to-be-installed tools.)

### Conda 
You do not have to install each tool one by one on your own. During the workshop, I will walk you through every software installation, as it could be the hardest part. As much as I love to prepare an environment.yml file, which includes compatible tools and encapsulates the software installation to one-line command, you will not learn if you do not do it yourself. 

**I recommend using [mamba](https://mamba.readthedocs.io/en/latest/user_guide/mamba.html) (a faster version of conda), which can be installed through [Miniforge](https://github.com/conda-forge/miniforge). If you have not had Miniforge or Mamba installed, please follow this [installation instruction](https://informatics.fas.harvard.edu/resources/tutorials/installing-command-line-software-conda-mamba)**



















