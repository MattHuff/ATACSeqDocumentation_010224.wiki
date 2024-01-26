While it is good to know how to create BED files and produce peaks files using MACS2, I ran into difficulties in visualizing this data. By contrast, converting the BAM files to BigWig format files allows for easier visualization with the `trackplot` package.

## Create Deeptools Environment

```
mamba create -n deeptools deeptools
```

## 1. Convert BAM to BigWig

Be sure to create index files for the final BAM files (as described in Step 4.)

```
#!/bin/bash

#PBS -N 5d_bigWigs
#PBS -l select=1:ncpus=16:mem=200gb
#PBS -l walltime=00:30:00
#PBS -j oe

source ~/.bashrc
mamba activate deeptools
cd $PBS_O_WORKDIR

for b in /zfs/musc3/huffmat/ATAC-Seq/analysis/4_filter_bam/4d_filterUnique/*.bam
do
	BASE=$( basename $b | sed 's/_uniqueOnly.bam//g')
	echo "Input BAM $b"
	echo "BASE $BASE"

	bamCoverage -b $b -o ${BASE}.bw

done
```

## Correct Chromosome Names

I downloaded the human genome as it was available on NCBI, but this version of the assembly has naming issues that make it incompatible with programs like `trackplot`. For example, while the UCSC version of the Hg38 assembly labels Chromosome 17 as `chr17`, the NCBI assembly labels it `NC_000017.11`. Because the names don't match, most programs are likely to fail. For future analyses, I will seek out a version of the assembly that uses the UCSC naming. For now, I've created a python script to convert the chromosome names from the NCBI names to the UCSC names.

### Obtain Chromosome Names

I copied the raw text of [this file](https://github.com/dpryan79/ChromosomeMappings/blob/master/GRCh38_RefSeq2UCSC.txt) into a text file in the same directory as my BigWig files. This will be used as an input into a script that will rename the chromosomes.

### Rename Chromosomes - Python Script

This program has some dependencies, so make sure you are in an environment where you will have access to them. The key dependency, `pyBigWig`, will be installed when you create the environment with `deeptools`, so I'd recommend running it while this environment is active.

```
#!/usr/bin/env python
import argparse, sys, re
import pyBigWig

# This code is based on the python script described in the following link:
# https://www.biostars.org/p/322341/

# 1. Set-up inputs and outputs

input_bw = sys.argv[1]

ref_file = "GRCh38_RefSeq2UCSC.txt"

output_bw = re.sub(".bw", "_UCSC.bw", input_bw)

#print(input_bw)
#print(output_bw)

# 2. Create dictionary from reference file

d = {}
f = open(ref_file)
for line in f:
    cols = line.strip().split("\t")
    if len(cols) < 2 or cols[1] == "":
        continue
    d[cols[0]] = cols[1]
f.close()

# 3. Rewrite BW with new Chr names

bw = pyBigWig.open(input_bw)
hdr = [(d[chrom], length) for chrom, length in bw.chroms().items() if chrom in d]
bwOutput = pyBigWig.open(output_bw, "w")
bwOutput.addHeader(hdr)
for chrom, length in bw.chroms().items():
    ints = bw.intervals(chrom, 0, length)
    if len(ints):
        if chrom in d:
            bwOutput.addEntries([d[chrom]] * len(ints),
                                [x[0] for x in ints],
                                ends=[x[1] for x in ints],
                                values=[x[2] for x in ints])
bw.close()
bwOutput.close()
```

This script can be run in one of two ways. First, on one file at a time:

```
python rename_chrs.py example_file.bw
```

Alternatively, you can use a `for` loop to allow the script to run on each file in your directory:

```
for b in *.bw
do
	python rename_chrs.py $b
done
```