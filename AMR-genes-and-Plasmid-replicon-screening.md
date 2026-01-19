This wiki describes two complementary strategies to identify antimicrobial resistance (AMR) genes and plasmid replicons in metagenomic samples:
1. **Assembly-based screening**
2. **Read-based screening**

Each strategy includes codes for **AMR gene detection** and **Plasmid replicon detection**

**But for now we will only follow the Assembly-based screening**

## 1. Create Working Environment
Create separate environments for Abricate and AMRFinderPlus, putting the newest version of those two in the same env could cause conflicts in dependencies.
```bash
    mamba create -n abricate -c conda-forge -c bioconda abricate=1.2.0 -y #environment name is abricate
    mamba create -n amrfinder -c conda-forge -c bioconda ncbi-amrfinderplus=4.2.5 -y #environment name is amrfinder. you can change if you want
```
Or you can install the abricate lastest version in your environment of choice, just need to make sure it will not conflict with the existing packages.

```bash
   mamba install -c conda-forge -c bioconda abricate=1.2.0
```
Update the AMRFinderPlus database:

``` bash
    mamba activate amrfinder #activate the amrfinder environment, change the environment name if yours is different
    amrfinder --update 
```
For more information about Abricate or AMRFinderplus, please visit the git hub of the packages
For example, if you want to update databases that Abricate uses for screening, the command-line for doing it could be found on [Abricate github](https://github.com/tseemann/abricate?tab=readme-ov-file) 

```bash
Updating the databases
# force download of latest version
% abricate-get_db --db ncbi --force

# re-use existing download and just regenerate the database
% abricate-get_db --db ncbi
```

## 2. Assembly-Based Screening
Assembly-based screening detects AMR genes and plasmid replicons from contigs or MAGs. 
You can also screen genes on MAGs after binning.

### AMR Gene Screening (AMRFinderPlus)
Run AMRFinderPlus on **polished, filtered assemblies** to detect AMR genes using NCBI's Pathogen Detection Reference Gene Catalog 

```bash
amrfinder -n {your_filtered_assembly.fasta} -o {your_output.tsv} --name {assembly_name_or_sample_name} --threads {threads} --plus 
# --plus enables extra gene categories (stress, virulence, biocides).
```

### Plasmid Replicon Screening (Abricate) 
Now we will screen plasmid replicon of polised, filtered assembly using Plasmidfinder database
ABRicate could be used for mass screening of contigs for antimicrobial resistance or virulence genes. 
It comes bundled with multiple databases: NCBI, CARD, ARG-ANNOT, Resfinder, MEGARES, EcOH, PlasmidFinder, Ecoli_VF and VFDB, VICTORS, BacMet.
If you want to screen AMR genes against CARD or Resfinder database, you could also use ABRicate


```bash
mamba activate abricate #activate the environment, change the environment name if yours is different
abricate {your_filtered_assembly.fasta} --db {database_name} -t {threads} > {your_output.tab)

#e.g. --db plasmidfinder
#database.name could be ncbi/card/resfinder (for screening of AMR genes) or plasmidfinder (for screening of replicon)
```
DONEEEEEEEEEEEEEEEEEEEEEEEE. easy peasy
## 3. Read-Based Screening
This section is optional. 
I noted it here for anyone who may want to return later, try to perform and compare results from both approaches. 
In general, read-based AMR screening offers higher detection sensitivity and avoids the computational cost of assembly, but it can suffer from lower taxonomic resolution and provides limited or no information about the genomic context of detected AMR genes. 
Assembly-based screening can reveal contig-level or genome-level context (e.g., which host genome or species an AMR gene belongs to), but it requires sufficient sequencing coverage. As a result, low-abundance AMR genes may be missed.

### **Option A — Using Abricate (Not recommended)**
Abricate works on FASTA input, and the code implemented underneath Abricate could convert FASTQ to FASTA, so your input could be FASTQ.
However, because Abricate relies on BLASTn for sequence alignment, it is not optimally designed for mapping large volumes of short reads (e.g., gigabases of metagenomic data) to a gene database. 
In addition, Abricate was not originally intended for read-based metagenomic screening, but rather for identifying resistance genes in assembled contigs or complete genomes. Its performance and scalability for read-level analysis are limited (slowwwwwww) compared with tools developed for read mapping.

```bash 
abricate {path_to_reads_WOH.fastq} --db {database_name} -t {threads} > {path_to_your_output.tab}
# --db ncbi 
# --db card
# database name could be listed by running abricate --list
```
### **Option B — Using KMA (recommended for metagenomic reads)**
Install KMA
```bash
cd ~
git clone https://bitbucket.org/genomicepidemiology/kma.git
cd kma && make
export PATH="$PATH:$HOME/kma"
```
Download AMRFinder Database or you could use the one located in Abricate package
```bash
#create directory for database
mkdir -p {path_to_db_folder} 
cd {path_to_db_folder} 

#download CDS of AMR genes from NCBI 
wget -qN --show-progress https://ftp.ncbi.nlm.nih.gov/pathogen/Antimicrobial_resistance/AMRFinderPlus/database/latest/AMR_CDS.fa 
mv AMR_CDS.fa NCBI_AMR.fa #change file name
```

```bash
#download plasmidfinder database
#create directory for database
mkdir -p {path_to_db_folder} 
cd {path_to_db_folder} 
wget https://bitbucket.org/genomicepidemiology/plasmidfinder_db/get/HEAD.zip -O plasmidfinder.zip
unzip plasmidfinder.zip
cat genomicepidemiology-plasmidfinder_db-07648fddc4c6/*.fsa > ../plasmidfinder.fasta
```

```bash
#index both databases with kma. Run seperated code for each database (one for NCBI, one for plasmidfinder)
kma -index -i {Database_sequences.fa} -o {Database_name}
```

```bash
#Mapping human-filtered reads to NCBI_AMR/plasmidfinder database using kma
kma -i {Reads_WOH_fastq} -bcNano -bc 0.7 -ef -sam -o {prefix_for_output} -t_db {path_to_databse_location} > {path_to_your_sam_output.sam}
```

The output for AMR/replicon detection need to be processed in order to create the feature table. This could be done using a Python script or R script. 

# Reference for read-based mapping for detection of AMR genes
Bloemen, B., Gand, M., Vanneste, K. et al. Development of a portable on-site applicable metagenomic data generation workflow for enhanced pathogen and antimicrobial resistance surveillance. Sci Rep 13, 19656 (2023). https://doi.org/10.1038/s41598-023-46771-z

