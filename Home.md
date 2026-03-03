Welcome to the bat-distribution-connectivity wiki!

This wiki will follow the different steps necessary to setup and run the
pipeline.

Considering the workload of some data extractions and model running this project
is developped considering that you have access to a computing platform, such as
[in2p3](https://doc.cc.in2p3.fr/en-index.html) running linux and [SLURM job
manager](https://slurm.schedmd.com/).

Everybody might not be at ease with working in a linux terminal, in the Notes
about SLURM section we mention or link to ressources about some of the basics that are necessary to edit and run scripts from the terminal.

Nota : all the section titles on this page link to the different parts of the
wiki, that acts as a tutorial for running the pipeline.

The pipeline works in the following logic :

![Illustration of the main pipeline](https://raw.githubusercontent.com/wiki/Charlotte-Roemer/bat-distribution-connectivity/Pipeline.png)
## [[1. Setting your environment up | 1.-Setting-your-environment-up]]

First, clone this repository : click the green "Code" button above and copy the
https link, go to your platform of choice and run :

```bash
# from in2p3 ssh session or other platform
git clone https://github.com/Charlotte-Roemer/bat-distribution-connectivity.git
```

Though it is mostly a R language project, we use conda to maintain both R and
python libraries. So if you dont have it installed follow the instructions given
[on the official page](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html).

Follow the steps listed in the [first part of this tutorial](https://github.com/Charlotte-Roemer/bat-distribution-connectivity/wiki/1.-Setting-your-environment-up).

## [[2. Getting and setting up your data | 2.-Getting-and-setting-up-your-data]]

Some data can be downloaded, some must be calculated with the scripts located in
the [data_management folder](https://github.com/Charlotte-Roemer/bat-distribution-connectivity/tree/main/data_management), other will be extracted with the [Pipeline_GIS.R script](https://github.com/Charlotte-Roemer/bat-distribution-connectivity/wiki/3.-Extracting-variables).

## [[3. Extracting variables | 3.-Extracting-variables]]

Once the data sources are available, we can extract the variables for both the
training dataset and the predict dataset. It is all detailled in the [wiki](https://github.com/Charlotte-Roemer/bat-distribution-connectivity/wiki/3.-Extracting-variables).


## [[4. Training models and predicting maps | 4.-Training-models-and-predicting-maps]]

with our data_train.csv and data_pred.csv, we can now evaluate our models and
start predicting maps. Go to the [associated section](https://github.com/Charlotte-Roemer/bat-distribution-connectivity/wiki/4.-Training-models-and-predicting-maps) for more informations.


## [[5. Plotting, analyzing and extras | 5.-Plotting,-analyzing-and-extras]

In the extra_scripts folder, you’ll find scripts to analyze and compare the
different models as well as the necessary to plot maps by species.

more coming soon
