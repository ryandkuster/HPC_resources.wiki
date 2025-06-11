### Fresh installation of miniconda3 to scratch directory

If you're comfortable re-installing miniconda3 from scratch into your scratch directory, here is a way:

First, make sure your SCRATCHDIR variable is set to the new isaac24 location

```bash

# add to your ~/.bashrc
export SCRATCHDIR="/lustre/isaac24/scratch/<you username goes here>"
```

If you have any previous conda init lines in your `~/.bashrc`, remove them. They look like the following:

```
# >>> conda initialize >>>
# !! Contents within this block are managed by 'conda init' !!
__conda_setup="$('/lustre/isaac24/scratch/rkuster/miniconda3/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else
    if [ -f "/lustre/isaac24/scratch/rkuster/miniconda3/etc/profile.d/conda.sh" ]; then
        . "/lustre/isaac24/scratch/rkuster/miniconda3/etc/profile.d/conda.sh"
    else
        export PATH="/lustre/isaac24/scratch/rkuster/miniconda3/bin:$PATH"
    fi
fi
unset __conda_setup
# <<< conda initialize <<<
```

Now install miniconda fresh.

```bash
mkdir -p $SCRATCHDIR/miniconda3
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O $SCRATCHDIR/miniconda3/miniconda.sh
bash $SCRATCHDIR/miniconda3/miniconda.sh -b -u -p $SCRATCHDIR/miniconda3
rm $SCRATCHDIR/miniconda3/miniconda.sh
source $SCRATCHDIR/miniconda3/bin/activate
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
$SCRATCHDIR/miniconda3/bin/conda init
source .bashrc
```

If you want base when you log in, run the following:

```bash
conda config --set auto_activate_base true
source .bashrc
```