The Read Trimming step aims to improve the input reads, either by removal of adapter reads that are not in the organism's genome or by removal of low-quality bases that may negatively affect your results. While these reads did not have any detected adapter sequences, I trimmed them due to an abundance of low-quality bases at the beginning of the reads, including some uncalled bases.

## Installing Trimmomatic

I chose to use [Trimmomatic](https://github.com/timflutre/trimmomatic) for this analysis, which is one of multiple trimming softwares available for use. While it is available to be installed through GitHub, I chose to download it using a mamba environment:

```
mamba create -n trimmomatic trimmomatic
mamba activate trimmomatic
```

### Getting adapter files

Trimmomatic includes a list of adapter files that I like to use as an input in my command, even if I do not have confirmed adapters. However, if you are using a Mamba environment, you may not know their location. I found them in my environment (a Mamba environment named `miniconda`) in `~/miniforge3/envs/trimmomatic/share/trimmomatic-0.39-2/adapters/`. If all else fails, you can download the files from GitHub and upload them to the server.

However you obtain the files, I like to merge them into a single file with the following command:

```
cat ~/miniforge3/envs/trimmomatic/share/trimmomatic-0.39-2/adapters/*.fa > all.fa
```

If you do this, however, you will need to edit the final file to ensure that there are new lines between where the last sequence of one file ends and the sequence name of the first file begins. Otherwise, you may not get complete filtering because some adapters will be considered "nonsense."

## Run Trimmomatic

```
#!/bin/bash

#PBS -N 2_trimmomatic
#PBS -l walltime=01:15:00
#PBS -j oe

source ~/.bashrc
mamba activate trimmomatic
cd $PBS_O_WORKDIR

for R1 in /zfs/musc3/huffmat/ATAC-Seq/raw_data/*_r1.fastq.gz
do
	R2=`sed 's/_r1/_r2/' <(echo $R1)`
	BASE=$( basename $R1 | sed 's/_r1.fastq.gz//')
	echo "R1 $R1"
	echo "R2 $R2"
	echo "BASE $BASE"

	trimmomatic PE \
		$R1 \
		$R2 \
		${BASE}_1.trimmed.paired.fastq \
		${BASE}_1.trimmed.unpaired.fastq \
		${BASE}_2.trimmed.paired.fastq \
		${BASE}_2.trimmed.unpaired.fastq \
		ILLUMINACLIP:/zfs/musc3/huffmat/ATAC-Seq/analysis/2_trimmomatic/all.fa:2:30:10:2:keepBothReads \
		LEADING:3 \
		TRAILING:3 \
		SLIDINGWINDOW:4:10 \
		MINLEN:30 \
		>& ${BASE}.trim.out
done
```

## Rerun FastQC

To gauge how well our trimming step improved the input reads, run FastQC again. I like to run this in a sub-directory within the directory where I run trimming:

```
mkdir fastqc_trim
cd fastqc_trim
```

Run the following as a `.qsh` script:

```
#!/bin/bash

#PBS -N 1_Fastqc
#PBS -l walltime=00:20:00
#PBS -j oe

source ~/.bashrc
mamba activate fastqc
cd $PBS_O_WORKDIR

for f in /zfs/musc3/huffmat/ATAC-Seq/analysis/2_trimmomatic/*.paired.fastq
do
	filename=$(basename "$f")
	base="${filename%%.fastq*}"
	echo "filename $filename base $base"
	mkdir -p $base.fastQC

	fastqc -o $base.fastQC --threads 10 $f >& $base.fastQC.out
done
```

Once this is done, run multiqc:

```
mamba activate fastqc
multiqc .
mv multiqc_report.html jordan_ATAC_trimmed_multiqc_report.html
```