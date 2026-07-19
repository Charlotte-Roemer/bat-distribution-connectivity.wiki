The goal here is to use the distribution predictions to define patches (hotspots of activity) from which to sample origin and goal locations, and then to calculate the random shortest path.

## 5.1 Designing patches

You can run the script for one or several species and for a specific type of model. The last argument is whether you trained models for each season separately ("season") or for the whole year ("year"). Patches will be created for spring and for autumn.

One species:
```bash
sbatch Create_patches_for_connectivity_model.slurm "Pippip" "90" "france_met" "None" "acticlass" "all" "2026-05-01" "season"
```

If several species:
```bash
export bat_species=(Minsch Barbar Nyclei Nyclas Nycnoc Eptser Eptnil Pipkuh Pipnat Pippip Pippyg Rhifer)

for bat in "${bat_species[@]}";
    do
        sbatch Create_patches_for_connectivity_model.slurm $bat 90 "france_met" "None" "acticlass" "all" "2026-05-01" "season";
    done;
```

## 5.2 Calculating connectivity

You can run the script for one or several species and for a specific type of model. The option theta (15 as default) is the degree of randomness of the walk. You have to select the season to run the paths.

One species:
```bash
sbatch Connectivity_model.R "Pippip" "90" "france_met" "None" "acticlass" "all" "2026-05-01" "15" "spring"
```

If several species:
```bash
export bat_species=(Minsch Barbar Nyclei Nyclas Nycnoc Eptser Eptnil Pipkuh Pipnat Pippip Pippyg Rhifer)

for bat in "${bat_species[@]}";
    do
        sbatch Connectivity_model.slurm $bat 90 "france_met" "None" "acticlass" "all" "2026-05-01" "15" "spring";
    done;
```

## 5.3 Stack results

You can run the script for one or several species. Paths will be stacked for spring and for autumn.

One species:
```bash
sbatch Stack_results.slurm "90" "Pipnat "french_neighbours"
```

If several species:
```bash
export bat_species=(Minsch Barbar Nyclei Nyclas Nycnoc Eptser Eptnil Pipkuh Pipnat Pippip Pippyg Rhifer)

for bat in "${bat_species[@]}";
    do
        sbatch Stack_results.slurm 90 $bat "french_neighbours";
    done;
```
