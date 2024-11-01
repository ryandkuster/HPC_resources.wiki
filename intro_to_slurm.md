# TODO

- [ ] How to decide which settings to use for a job
- [ ] Check documentation for recommendations on num CPUs, memory, etc
- [ ] Check syntax, run on short qos
- [ ] Estimate start time sbatch --test
- [ ] Helpful commands for seeing job information
- [ ] sacct, sinfo
- [ ] Node info commands
- [ ] Scontrol show node
- [ ] How to choose a particular qos/partition
- [ ] Show-qos (sacctmgr)
- [ ] Parsing common slurmstepd error messages and log files

```bash

```

```bash
squeue -u <yourusername>
```

## Which partition will work the fastest for my job?

### Empirical test

Make a new sbatch file called `test_short.sbatch` with the following content:

```bash
#!/bin/bash
#SBATCH -J bwa
#SBATCH --nodes=1
#SBATCH --cpus-per-task=1
#SBATCH -A ISAAC-UTK0011
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 01:00:00

sleep 600
```
> [!NOTE]
> _Don't run this with sbatch just yet!_

Now make another file called `test_campus.sbatch`. It might be helpful to just use `cp` from the previous file.

```bash
#!/bin/bash
#SBATCH -J bwa
#SBATCH --nodes=1
#SBATCH --cpus-per-task=1
#SBATCH -A ISAAC-UTK0011
#SBATCH -p campus
#SBATCH -q campus
#SBATCH -t 01:00:00

sleep 600
```

> [!NOTE]
> _Don't run this with sbatch just yet!_


Now, using the `--test-only` flag, let's see which partition will run first with the exact same resource requests:

```bash
sbatch --test-only test_short.sbatch
sbatch --test-only test_campus.sbatch
```