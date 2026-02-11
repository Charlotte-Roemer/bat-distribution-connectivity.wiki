# 1. Setting your environment up

## 1.1 Installing conda environment

After cloning the repo on your machine and with conda/miniconda installed, run the following to install the conda environment:

```bash
cd bat-distribution-connectivity
conda install --name bmre --file env_bmre.txt
```

## 1.2 Setting variables

You must create a variable file for the scripts to know the location of your folders:

```bash
touch variables.R
# then edit it with your editor of choice :
vim variables.R
```

```R
# variables.R

project_path <- "complete location to the bat-distribution-connectivity
    folder"
data_path <- "complete location to your data path (where observations, GIS
    folders are)"
```
