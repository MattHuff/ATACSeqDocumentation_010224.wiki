We identified novel and known motifs in our peaks using [Homer](http://homer.ucsd.edu/homer/motif/).

## Installing Homer

```
mamba create -n homer homer
mamba activate homer
```

## Fix BED files

This analysis was run on four sets of peak results:

1. ATAC Down, RNA Down
2. ATAC Down, RNA Up
3. ATAC Up, RNA Down
4. ATAC Up, RNA Up

The BED files I received only contained 3 columns - the chromosome number and the start and stop positions. Homer requires a 6-column bed file, including a unique peak ID and stranding, and needs the full chromosome name, not just the name. I created a Python script - `fix_beds.py` - to create a new BED output file:

```
#!/usr/bin/env python
import sys, re

input_file = sys.argv[1]

id_prefix = sys.argv[2]

output_file = re.sub(".txt", "", input_file)

id_number = 1
inhandle = open(input_file)
outhandle = open(output_file, "w")
for i in inhandle:
    line = i.rstrip().split("\t")
    if line[0] == "Chr":
        out_line = [line[0], line[1], line[2], "Peak_ID", "LFC", "Strand\n"]
        outhandle.write("\t".join(out_line))
    else:
        if line[2] < line[1]:
            strand = "-"
        else:
            strand = "+"
        final_chr = "chr" + line[0]
        peak_id = id_prefix + str(id_number)
        out_line = [final_chr, line[1], line[2], peak_id, ".", strand + "\n"]
        outhandle.write("\t".join(out_line))
        id_number += 1

inhandle.close()
outhandle.close()

```

For example, to fix the "ATAC Down, RNA Down" BED file, you would run the command as follows:

```
python fix_beds.py ATAC_Down_RNA_Down.bed.txt drd
```

## Run Homer

This is a program that has to be run with individual qsub submissions - even with a for loop, the submission will end once the first object in the loop has been analyzed. The general format to run your jobs will look as follows:

```
#!/bin/bash

#PBS -N 6_runHomer
#PBS -l select=1:ncpus=16:mem=200gb
#PBS -l walltime=01:00:00
#PBS -j oe

source ~/.bashrc
mamba activate homer
cd $PBS_O_WORKDIR

findMotifsGenome.pl $PBS_O_WORKDIR/ATAC_Down_RNA_Down.bed hg38 $PBS_O_WORKDIR/ATAC_Down_RNA_Down_out/ -size 200 -mask
```

All of your output files of interest will be in the output directory you specified in the third option (in the above example, it is `ATAC_Down_RNA_Down_out/`.

## Find Peaks with a Specific Motif

The frustrating thing about Homer is that, while it provides a count of peaks containing a specific motif, the output does not include a file saying _which_ peaks contain the motif. You can get this information by re-running `findMotifsGenome.pl` with additional options.

First, check if your motif of interest is in the `knownResults` directory in your output directory of interest. For example, if you are searching for "Fra1" motifs, you can search for it as follows:

```
grep "Fra1" ATAC_Down_RNA_Down_out/knownResults/*
```

If this motif was flagged as significant in your run, it will be present in a motif file. For this example, we'll say it's in `known1.motif`. We will use this file to find peaks containing this motif:

```
findMotifsGenome.pl ATAC_Down_RNA_Down.bed hg38 known6.motif2 -find ATAC_Down_RNA_Down_out/knownResults/known1.motif > drd_known1.motif
```

This produces an output file containing peaks with the motif of interest.