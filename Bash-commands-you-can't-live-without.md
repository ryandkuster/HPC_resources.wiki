First off, bash commands are *endless*, and there are a lot of great resources out there to gain new skills.

[For instance, here's a very nice buffet of how some command line tools can immediately be put to use](https://github.com/onceupon/Bash-Oneliner).

```{bash}
# find empty files of a given suffix
find . -type f -name "*.suffix" -empty
```

```{bash}
# find and delete empty files
find . -type f -empty -delete
```

```{bash}
# skip the first line in a file
tail -n +2 filename
```

```{bash}
# use conditional to compare columns in a tsv
awk '{if ($2 > $3) print $1, $3, $2; else print $1, $2, $3}' OFS="\t" input.bed > output.bed
```

```{bash}
# modify bashrc to make new files group writeable by default, add:
umask 002 # 000 000 010 in binary (thanks, Izaak!)
```

```{bash}
# combine the columns of one file with another (same length)
# here we replace (tr = translate) the tab from the first file with commas
cut -f1,2 file1.tsv | tr '\t' ',' | paste -d, - file2.csv > combined.csv
```

```{bash}
# iterate over multiple column values in bash without using cut (provide delimiter)
while IFS=$'\t' read -r accession filename ; do ...
```

```{bash}
# check which files are in a tar.gz
tar -tzf file.tar.gz
```

```{bash}
# Lines unique to file1.txt
comm -23 file1_sorted.txt file2_sorted.txt

# Lines unique to file2.txt
comm -13 file1_sorted.txt file2_sorted.txt
```

```{bash}
# to count the number of characters in a fasta file:
grep -v "^>" gfile.fasta | tr -d '\n' | wc -c
```

```{bash}
# strip off last two directories of current dir
proj_dir="${PWD%/*/*}"
```

```{bash}
# GNU parallel (run only 10 commands at a time from a file with hundreds of commands)
cat commands.sh | parallel -j 10
```

```{bash}
# get the total count of a character in a file
grep -o -i "a" fortune_primary_v1.4.0_masked_chrs.fasta | wc -l
```

```{bash}
# concatenate multiple gzipped files without intermediate unzipping
cat filea.txt.gz fileb.txt.gz > filec.txt.gz
```

```{bash}
# copy actual files instead of symlinks
cp -rL <srmlink> .
```