This project is very ressource consumming, it is recommended to use a cluster to
run some of the scripts. On most clusters the job schedulling is done by
[SLURM](https://slurm.schedmd.com).

In this wiki I’ll put some basics and tips about the way I use it. For a more in
depth usage refer to [slurm’s documentation](https://slurm.schedmd.com/documentation.html) and your cluster’s guidelines ([here for in2p3](https://doc.cc.in2p3.fr/fr/Computing/computing-introduction.html)).

Since I’ve last used slurm on the in2p3 cluster, all the exemples to come
reflect the parameters for this specific platform.

## 0. Terminal basics

### 0.1 Commands
All along this wiki we will use commands that are meant to be ran in a linux
terminal (bash), in order to follow you must understands some of its basics :
- ~ : home (that’s where your terminal session usually starts).
- . : dot represents the current directory.
- .. : two consecutive dots represent the parent directory.
- ls : lists the content of the directory you are in.
- pwd : tells you in which directory you are.
- cd : change directory, is used to move to a different directory.
- mv : move, displace or rename files and directories.
- cp : copy file and directories.
- nano : nano is a text editor (nano file.txt, run Ctrl+X to save and escape
when finished).

For a more thorough tutorial about linux you can refer to [this
page](https://itsfoss.com/linux-terminal-basics) or any of the numerous webpages
that do the same.

### 0.2 About the code blocs in this tutorial

In this tutorial we use a lot of code blocs that can be of two types :

#### 0.2.1 text/script files

If they start with a '#' followed by a file name, it means that we are showing a
text file (probably some script) either for your understanding, or because you
need to edit it to adapt the script to your session. 

The fist '#' followed by the file name must not appear in the real file, it is just
an indication.

```bash
# some_file.py

# here you can modify the variables as you want :

a = 1
b = 2
print(a + b)
```

#### 0.2.2 Command calls

If there is no file name at the start, it means that the following lines are
commands to run in your terminal directly, everything after '#' is ignored and
can thus be used as comments and indications about what is happening.


```bash
cd your_project # means you must change directory to your main project
Rscript your_script.R
```

## 1. Basics

A slurm script sets ressources for a given job (time, cpus, memory...) as wel
as elements to follow the job’s progress (job-name, email updates).

Here is an example of a basic slurm script on in2p3 with 3 days of running time,
single tasked and 140Go of RAM. It will send an email to the user when finishing
or failing.

(notice the first line that indicates a file 'example.slurm'), be careful, slurm
files **must** start with '#!/bin/bash', and the following lines starting by
'\#SBATCH' are not comments but parameters for slurm)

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
