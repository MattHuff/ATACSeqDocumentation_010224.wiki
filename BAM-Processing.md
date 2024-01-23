The direct output of Bowtie2 will include reads we should remove - these include mitochondrial DNA (mtDNA), duplicate reads, and unpaired reads. This step of the documentation is about cleaning up the output of Bowtie2 for the peak calling step.

## 4a. Filter out mtDNA

We will filter out mtDNA by identifying any reads that aligned to the mitochondrial sequence in the genome. For the version of the genome I used, this is named `NC_012920.1`. Other version may label it more sensibly, such as `chrMt`. Check the Fasta file you have before running this step to make sure the Mt genes are correctly filtered.

```
#!/bin/bash

#PBS -N 3_bowtie
#PBS -l select=1:ncpus=16:mem=200gb
#PBS -l walltime=01:00:00
#PBS -j oe

source ~/.bashrc
mamba activate bowtie
cd $PBS_O_WORKDIR

for b in /zfs/musc3/huffmat/ATAC-Seq/analysis/3_bowtie2/*.bam
do
	BASE=$( basename $b | sed 's/_bowtie_sorted.bam//g')
	echo "Input BAM $b"
	echo "BASE $BASE"

	samtools view -h $b |
		/zfs/musc3/huffmat/ATAC-Seq/analysis/4_filter_bam/ATAC-seq/atacseq/removeChrom.py - - NC_012920.1 |
		samtools view -bSh |
		samtools sort -o ${BASE}_noMT_sorted.bam

done

### Index filtered MT

```

As mentioned in the page on Bowtie, it is always a good idea to index your new BAM files.

```
mamba activate samtools

for b in *.bam
do
	samtools index $b
done
```

## 4b. Filter out unpaired

```
#!/bin/bash

#PBS -N 4b_filterPairs
#PBS -l select=1:ncpus=16:mem=200gb
#PBS -l walltime=01:00:00
#PBS -j oe

source ~/.bashrc
mamba activate bowtie
cd $PBS_O_WORKDIR

for b in /zfs/musc3/huffmat/ATAC-Seq/analysis/4_filter_bam/4a_removeMt/*.bam
do
	BASE=$( basename $b | sed 's/_noMT_sorted.bam//g')
	echo "Input BAM $b"
	echo "BASE $BASE"

	samtools view -bh -f 3 $b |
		samtools view -bSh |
		samtools sort -o ${BASE}_paired_sorted.bam


```

### Index

```
mamba activate samtools

for b in *.bam
do
	samtools index $b
done
```

## 4c. Mark and Remove Duplicates

Whereas the previous steps used `samtools` for filtering, this command uses a new package, Picard Tools. This is a set of tools that is also used to manipulate SAM/BAM files, and is most commonly used in Variant Calling pipelines. We are using its `MarkDuplicates` command to find and remove reads that are identical to others.

```
#!/bin/bash

#PBS -N 4c_removeDups
#PBS -l select=1:ncpus=16:mem=200gb
#PBS -l walltime=01:00:00
#PBS -j oe

source ~/.bashrc
mamba activate picard
cd $PBS_O_WORKDIR

for b in /zfs/musc3/huffmat/ATAC-Seq/analysis/4_filter_bam/4b_filterUnpaired/*.bam
do
	BASE=$( basename $b | sed 's/_paired_sorted.bam//g')
	echo "Input BAM $b"
	echo "BASE $BASE"

	picard MarkDuplicates I=$b O=${BASE}_noDups.bam M=${BASE}_dups.txt REMOVE_DUPLICATES=true
done

```

### Index

```
mamba activate samtools

for b in *.bam
do
	samtools index $b
done
```

## 4d. Get Unique Reads

```
#!/bin/bash

#PBS -N 4d_filter_unique
#PBS -l select=1:ncpus=16:mem=200gb
#PBS -l walltime=01:00:00
#PBS -j oe

source ~/.bashrc
mamba activate samtools
cd $PBS_O_WORKDIR

for b in /zfs/musc3/huffmat/ATAC-Seq/analysis/4_filter_bam/4c_picard/*.bam
do
	BASE=$( basename $b | sed 's/_noDups.bam//g')
	echo "Input BAM $b"
	echo "BASE $BASE"

	samtools view -b -q 10 $b > ${BASE}_uniqueOnly.bam
done

```

### Index


```
mamba activate samtools

for b in *.bam
do
	samtools index $b
done
```