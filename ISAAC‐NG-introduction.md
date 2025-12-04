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


```

## Killing jobs

Note that control + c will kill an active job in an interactive session (scancel <jobid> for slurm job).


