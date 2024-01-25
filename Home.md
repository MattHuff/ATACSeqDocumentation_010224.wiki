Welcome to the ATACSeqDocumentation_010224 wiki! This wiki will serve as a general guideline for the different programs used in an ATAC-Seq analysis.

Steps of the pipeline:
1. [[FastQC]] - Quality Control
2. [[Trimmomatic]] - Read Trimming
3. [[Bowtie2]] - Read Mapping
4. [[BAM Processing]] - Remove mtDNA Reads, Unpaired Reads, and Duplicate Reads
5. [[MACS2]] - Call Peaks
6. [[DeepTools]] - Convert BAMs to BigWigs
7. [[Tracklayer]] - Visualization with R
