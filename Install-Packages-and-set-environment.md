### Download and Install Miniconda
```
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-$(uname)-$(uname -m).sh"
```
```
bash Mambaforge-$(uname)-$(uname -m).sh
```

After installation is successful run the below command
```
source ~/.bashrc
```

### Install Packages for Genome analysis
```
mamba create -n Applied_Genomics -c bioconda -c conda-forge gdown fastqc fastp bowtie2 samtools bcftools megahit quast muscle prokka
```
