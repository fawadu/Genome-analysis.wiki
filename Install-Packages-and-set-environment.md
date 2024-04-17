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
mamba create -n env_name -c bioconda -c conda-forge <package_name>
```
### To update further Packages later
```
mamba install -n env_name -c bioconda -c conda-forge <package_name>
```
