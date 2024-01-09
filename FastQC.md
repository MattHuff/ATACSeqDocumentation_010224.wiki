FastQC is a package used to obtain quality control stats on your input samples. This can be used to identify samples with low quality scores across all reads, less reads than other samples, or significant adapter contamination. In practice, this is always a good idea to run.

I have previously described how I installed FastQC on [this page](https://github.com/MattHuff/SingleCellDocumentation_112023/wiki/FastQC), so I will not repeat this step. Similarly, I made a new directory - `ATAC-Seq/` where I keep the `raw_data` and `analysis` sub-directories. One change of note with this analysis is that the raw data was not already located on the server - it was downloaded on January 2, 2024, from a USB Drive provided by Jordan.

## Running FastQC

```
#!/bin/bash

#PBS -N 1_Fastqc
#PBS -l walltime=00:20:00
#PBS -j oe

source ~/.bashrc
mamba activate fastqc
cd $PBS_O_WORKDIR

for f in /zfs/musc3/huffmat/ATAC-Seq/raw_data/*.fastq.gz
do
	filename=$(basename "$f")
	base="${filename%%.fastq*}"
	echo "filename $filename base $base"
	mkdir -p $base.fastQC

	fastqc -o $base.fastQC --threads 10 $f >& $base.fastQC.out
done

```

## Running MultiQC

```
mamba activate fastqc
multiqc .
mv multiqc_report.html jordan_ATAC_raw_multiqc_report.html
```