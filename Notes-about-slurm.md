This project is very ressource consumming, it is recommended to use a cluster to
run some of the scripts. On most clusters the job schedulling is done by
[SLURM](https://slurm.schedmd.com).

In this wiki I’ll put some basics and tips about the way I use it. For a more in
depth usage refer to [slurm’s documentation](https://slurm.schedmd.com/documentation.html) and your cluster’s guidelines ([here for in2p3](https://doc.cc.in2p3.fr/fr/Computing/computing-introduction.html)).

Since I’ve last used slurm on the in2p3 cluster, all the exemples to come
reflect the parameters for this specific platform.

## 1. Basics

A slurm script sets ressources for a given job (time, cpus, memory...) as wel
as elements to follow the job’s progress (job-name, email updates).

Here is an example of a basic slurm script on in2p3 with 3 days of running time,
single tasked and 140Go of RAM. It will send an email to the user when finishing
or failing.

```bash
# example.slurm

#!/bin/bash

#SBATCH --job-name=my_example
#SBATCH --time=3-00:00:00
#SBATCH --partition=htc

#SBATCH --ntasks=1
#SBATCH --mem-per-cpu=140G
#SBATCH --cpus-per-task=1
#SBATCH --mail-user=username@mailservice.schtroumpf
#SBATCH --mail-type=END,FAIL

conda activate bmre # dont forget to activate your environment
Rscript my_script.R
```

## 2. Arguments

We might want to use the same script with varying parameters, slurms permits us
to do so by passing arguments.

Imagine a R script that prints whatever argument is passed :

```R
# whatsmyname.R
Argument1 <- commandArgs(trailingOnly = TRUE)[1]
cat(paste("Your name is", Argument1), fill = TRUE)
```

The slurm script would look like so (here "$1" means the first argument passed when calling the slurm script) :

```bash
# whatsmyname.slurm (remove this line, slurm scripts must start with #!/bin/bash)

#!/bin/bash

#SBATCH --job-name=whatsmyname
#SBATCH --time=00:00:10
#SBATCH --partition=htc

#SBATCH --ntasks=1
#SBATCH --mem-per-cpu=1G
#SBATCH --cpus-per-task=1
#SBATCH --mail-user=username@mailservice.schtroumpf
#SBATCH --mail-type=END,FAIL

Rscript whatsmyname.R $1
```

The arguments when calling a slurm script are put after its name, it would be called like so :

```bash
sbatch whatsmyname.slurm "Thomas"
> Your name is Thomas
```

In the same way, a script that would require multiple arguments would look like
that :

```bash
# Some slurm script called my_slurm_script.slurm
#!/bin/bash

#SBATCH --blablabla

Rscript my_script.R $1 $2 $3
```

And would be called like so :

```bash
sbatch my_slurm_script.slurm "first option" "second option" "third option"
```

## 3. Running multiple modalities with for loops

(this is more about bash scripting than slurm itself)

In this repo Random Forests have to be run for multiple species, the easiest way
to run multiple jobs is to create a list variable of the species and use a for
loop to iterate over the list :

```bash
# first, we declare a list of variables
export bat_species=(Minsch Barbar Nyclei Nyclas Nycnoc Eptser Eptnil Pipkuh Pipnat Pippip Pippyg Rhifer)

# then we iterate over this list to run the slurm script multiple times
for bat in "${bat_species[@]}";
    do
        sbatch grow_forests.slurm $bat ;
    done;

```

In the same way, it is possible to nest for loops in order to combine modalities :

```bash
export bat_species=(Minsch Barbar Nyclei Nyclas Nycnoc Eptser Eptnil Pipkuh Pipnat Pippip Pippyg Rhifer)
export threshold=(50 90 weighted)

for bat in "${bat_species[@]}";
    do
        for level in "${threshold[@]}";
            do 
                run_mod.slurm $bat $level;
            done;
    done;
```
