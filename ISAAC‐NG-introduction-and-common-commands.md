## Connect to ISAAC-NG

From your local computer terminal:

```{bash}
ssh <netid>@login.isaac.utk.edu
```

If your terminal isn't working, try Open OnDemand > Clusters > _ISAAC Shell Access at the [OIT HPSC](https://oit.utk.edu/hpsc/) page.
## Frequent commands

```{bash}
# change to a directory called data if it exists
cd data

# change to home directory
cd

# change back one directory
cd ..

# change back two directories
cd ../../

# print current working directory (full path)
pwd

# list contents of current working directory
ls

# list with more information (-l) in human readable format (-h)
ls -lh

# list contents of data directory nested in your home directory
ls ~/data

# makes a directory called data
mkdir data 

# add '-p' to avoid warnings about directories that already exist
mkdir -p data

# prints the word 'hello' to the terminal (stdout)
echo hello

# show memory/cpu/resources for current server; hit 'q' to quit
htop

# change ownership of a file/directory to add group permissions
chmod g+w data/

# print the contents of a file to stdout
cat sample_a.txt

# print the contents of a gzipped (.gz) file to stdout
zcat sample_a.txt.gz

# count the number of lines in a file
wc -l sample_a.txt

# see the first ten lines of a file
head -n 10 sample_a.txt

# use a pipe '|' to pass stdout to another command (here we can count all files with '_R1' in the name)
ls data/*_R1* | wc -l

# usa a pipe to peek at the first 4 lines of content in a gzipped file
zcat sample_a.txt.gz | head -n 4

# see the disk use (size) of a directory in human readable format
du -sch data/
```

## Common commands to be mindful of

```{bash}
# create a new copy of sample_a.txt into your home directory (if sample_a.txt already exists it will be overwritten)
cp sample_a.txt ~/sample_a.txt

# create a new copy of sample_a.txt in the same folder with a new name (if sample_b.txt already exists it will be overwritten)
cp sample_a.txt sample_b.txt

# copy an entire directory (recursively) into your home directory (if ~/data already exists it will be overwritten)
cp -r data/ ~/

# rename sample_a.txt in the same folder with a new name (if sample_b.txt already exists it will be overwritten)
mv sample_a.txt sample_b.txt

# remove a file (forever)
rm ./sample_a.txt

# remove a directory (forever)
rm -r data/

# add the word 'hello' at the end of sample_a.txt
echo hello >> sample_a.txt

# replace sample_a.txt content with 'hello' (seriously, be careful)
echo hello > sample_a.txt


```
## Running scripts

```{bash}
# run the contents of a bash script (uses current node)
bash script.sh

# run the contents of a sbatch script (uses specified partition/qos information in sbatch header)
sbatch script.sbatch
```

## Slurm commands

```{bash}
# see the current status your slurm job(s) in the queue
squeue --me

# cancel a slurm job (replace <job id> below with actual id from squeue --me above)
scancel <job id>
```

## Killing jobs

Note that control + c will kill an active job in an interactive session (scancel <jobid> for slurm job).


