## Command-line interface 
If you know me, you know that I spend 80% of my working hours in front of my two screens "coding". Coding is an arbitrary word, and this workshop is definitely not about coding. However, to make this work, we would need to code. Most of you are novices, like I used to be (if you are not, you can skip this page). In bioinformatics, we deal with big biological data and big calculations (forget Excel, it is unable to answer the phone right now). That is why we need the computer to organize, manipulate, and transform the data using its Central Processing Unit (CPU), Random Access Memory (RAM), storage (e.g., SSD and HDD), and Graphic Processing Unit (GPU). I know, those are hard-to-grasp words - in fact, it took me quite a few Googling hours to really understand those. So I do expect you to go home and Google them, or else one day, your tasks might crash, and you would not know why. Simply think of coding as you talking to the computer through a channel (shell), using a language that both of you can understand (bash - scripting language), so that it could do the job(s) that you want it to do. I am neither a neuroscientist nor a computer scientist, so I earn the privilege to draw this analogy: think of the CPU as the computer's prefrontal cortex (which handles complex thoughts and calculations); RAM and storage as the short-term and long-term memory, respectively, where the information is stored (even though we are not quite sure where memory is stored in the brain); and GPU as thousands of neurons working together to help you read this page.

Now enough of my (over) sharing, here are a couple of links that you should watch/read to get yourself familiarized with (1) shell, (2) bash, and (3) basic commands (navigate to folders/files, delete and create folders/files, pipes and filters):

[Our practicum](https://swcarpentry.github.io/shell-novice/01-intro.html)
1. [Introduction to Shell](https://www.youtube.com/watch?v=U3iNcBtycaQ)
2. [Files and Directories](https://www.youtube.com/watch?v=qrkvcX4HmYo)
3. [Creating and Deleting](https://www.youtube.com/watch?v=FmXtSATyuII)
4. [Pipes and Filters](https://www.youtube.com/watch?v=5crQ2hMCgcs)
5. [awk](https://www.geeksforgeeks.org/linux-unix/awk-command-unixlinux-examples/) - [employee.txt](https://github.com/Trang021200/Long-read_Metagenomics_training_Jan2026/blob/main/employee.txt) example file in the tutorial

Additional materials:

6. [Crazyhottommy](https://github.com/crazyhottommy/getting-started-with-genomics-tools-and-resources?tab=readme-ov-file#linux-commands): if you do not know this man, I do not care who you call yourself or what your job title is... you are not a bioinformatician at heart (not to me). Whenever you have time, dive into this repository because this could teach you more than any school could.
7. [Bioinformatics Crash Course](https://www.bioinformaticscrashcourse.com/2_LinuxTerminal.html)
7. [The Unix workbench](https://seankross.com/the-unix-workbench/)

...

(Bioinformatics may be a lot, but we are lucky to be in a field in which knowledge is abundant and free. Spend half an hour searching, you will find more than you ever need. Be proactive, the world is your oyster!)

## Conda/Mamba, Pip, Bioconda, Conda-forge, Miniforge

### Conda/Mamba 
* A package manager which installs software (think of your favorite instant noodle pack, all in one)
* An environment manager that creates isolated software folders: conda/mamba not only installs software, but it can also install the software in an isolated environment, so the dependencies do not conflict.

```bash
#install software
mamba install 

#create and activate environment 
mamba create -n 
mamba activate 
```

### Pip

Software could be written in different programming languages (Perl, C++, Python, R, etc.). Pip is like conda/mamba, but only installs Python packages. 

### Miniforge, miniconda
* Miniconda
An official Conda installer that requires minimal setup

Uses Anaconda's default channels (some institutions have licensing issues) 

* Miniforge
Since Anaconda is a company, academia often avoids it due to licensing issues. Miniforge, on the other hand, is a community-maintained Conda installer (maintained by the community, owned by the community -> license-friendly). 

Miniforge uses conda-forge channels.

### Bioconda, conda-forge, defaults

* They are all **channels**: a source (repository) of software packages
  * defaults: channel provided by Anaconda
  * conda-forge: community-maintained channel
  * bioconda: a specialized channel for bioinformatics software, built on top of conda-forge 

* Recommended setup 
```bash 
mamba config --add channels conda-forge 
mamba config --add channels bioconda 
#mamba config --add channels defaults
mamba config --set channel_priority strict

#The order matters, be careful with which command is run first
```

## Different file formats in bioinformatics 
This workshop is not "Introduction to Bioinformatics," so please go to [this page](https://rnnh.github.io/bioinfo-notebook/docs/file_formats.html#sequence-formats) and read about different file formats in bioinformatics. Also, Google is still free. 




 
