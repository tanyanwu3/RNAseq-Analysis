# 04 — Reference Alignment

```bash
#!/usr/bin/env bash
# The first line is a shebang: it tells the operating system to locate Bash through env and use it to interpret the script. It must remain the first line.


# Generic reference mapping template for existing sequencing libraries.
# Explanation 1:
# These Bash options generally stop the script after a failed command, reject any unset variables and report failure anywhere in a pipeline.
# They reduce the chance of continuing after a file-processing error.
set -euo pipefail

# Supply the verified reference path and sample identifier.
# Explanation 2:
# The first and second positional arguments are assigned to REF and SAMPLE.
# ${n:?message} reports an error if an argument is missing or empty. REF is a
# verified reference file path and SAMPLE is a filename label; quotes prevent
# splitting a path at spaces.
REF="${1:?reference FASTA}"; SAMPLE="${2:?sample identifier}"

# Create an output directory for alignment files.
# Explanation 3:
# mkdir creates a directory, and -p permits existing folders and creates missing parents.
# outputs/bam is the relative path for alignment files (bam becomes a directory in the outputs directory).
mkdir -p outputs/bam

# Build the reference index only if it is missing; use a writable reference directory.
# Explanation 4:
# if tests a condition;
# [[ ... ]] is Bash test syntax.
# "-f" checks whether a regular file exists and "!" reverses the result.
# $REF.bwt means the value of REF followed by the suffix .bwt.
# This full command invokes the index utility if that one file is absent.
# "then" begins the conditional command;
# fi ends it.
if [[ ! -f "$REF.bwt" ]]; then bwa index "$REF"; fi

# Map the existing paired reads and stream SAM records to coordinate-sorted BAM.
# Explanation 5:
# bwa mem produces alignment records from the specified files.
# "|" passes its standard output to samtools sort - which writes the named BAM file via -o; the final "-" indicates input from the pipe.
# ${SAMPLE} substitutes the sample label into paths.
# SAM is a text alignment format
# BAM is a compressed binary representation.
bwa mem "$REF" "outputs/trimmed/${SAMPLE}_R1.fastq.gz" "outputs/trimmed/${SAMPLE}_R2.fastq.gz" | samtools sort -o "outputs/bam/${SAMPLE}.bam" -

# Index the coordinate-sorted BAM file.
# Explanation 6:
# SAMtools index creates a companion lookup file for the corresponding named coordinate-sorted BAM. This helps with locating records by reference position.
samtools index "outputs/bam/${SAMPLE}.bam"




# HOW TO RUN THIS SCRIPT:
#
# bash 04_Reference_Alignment.sh \
#   <REFERENCE_FASTA> <SAMPLE_NAME>
#
# WHAT EACH PLACEHOLDER MEANS:
#
# <REFERENCE_FASTA>
#   The filename or path of the reference genome.
#   Example: GCF_000732965.1_ASM73296v1_genomic.fna
#
# <SAMPLE_NAME>
#   A short identifier for the sample being processed.
#   Example: 7665_001
#
# COMPLETE EXAMPLE:
# bash 04_Reference_Alignment.sh \
#   GCF_000732965.1_ASM73296v1_genomic.fna \
#   7665_001
#
# REQUIRED FILES BEFORE RUNNING:
# 1. GCF_000732965.1_ASM73296v1_genomic.fna
# 2. outputs/trimmed/7665_001_R1.fastq.gz
# 3. outputs/trimmed/7665_001_R2.fastq.gz
#
# EXPECTED OUTPUTS:
#
# outputs/bam/7665_001.bam
# outputs/bam/7665_001.bam.bai




```
