# 03 — Read Quality Control

```bash
#!/usr/bin/env bash
# The first line is a shebang: it tells the operating system to locate Bash through env and use it to interpret the script. It must remain the first line.

# 03 Read Quality Control

# Generic paired-end RNA-seq QC template; use the verified original input names.
# Explanation 1:
# set configures Bash error handling: -e generally stops on failure,
# -u flags undefined variables, and "pipefail" reports errors inside a pipe.
# This is a safety check for file processing
set -euo pipefail

# Read the two input filenames and a neutral sample identifier from positional arguments.
# Explanation 2:
# $1, $2 and $3 are positional arguments supplied when the script is invoked.
# ${1:?message} requires a nonempty value and reports the message if absent.
# The assignments save two paired-file paths and a sample identifier (e.g 7665_001, 7665_002, 7665_003).
# This generic template expects already verified inputs.
R1="${1:?first FASTQ}"; R2="${2:?second FASTQ}"; SAMPLE="${3:?sample identifier}"

# Create folders for the raw QC reports and filtered reads.
# Explanation 3:
# mkdir -p creates the two named subfolders if needed.
# The first folder stores the reports, and the second stores the processed files and associated reports.
mkdir -p outputs/fastqc_raw outputs/trimmed

# Inspect both raw read files before trimming.
# Explanation 4:
# FastQC produces quality summaries for existing sequencing files.
# -o specifies the report directory.
# Reports describe read-level quality characteristics
fastqc "$R1" "$R2" -o outputs/fastqc_raw

# Trim adapters and low-quality bases; save paired output and generated reports.
# Explanation 5:
# fastp is a read preprocessing program.
# lowercase "-i" and "-o" refer to the first input/output and uppercase "-I" and "-O" to the second.
# The paired output names use the sample identifier via ${SAMPLE}.
# --detect_adapter_for_pe is the recorded paired-end adapter-detection option;
# -j and -h name JSON (JavaScript Object Notation) (structured report) and HTML (browser-readable report) outputs.
fastp -i "$R1" -I "$R2" -o "outputs/trimmed/${SAMPLE}_R1.fastq.gz" -O "outputs/trimmed/${SAMPLE}_R2.fastq.gz" --detect_adapter_for_pe -j "outputs/trimmed/${SAMPLE}.json" -h "outputs/trimmed/${SAMPLE}.html"





# HOW TO RUN THIS SCRIPT:
#
# bash 03_Read_Quality_Control.sh \
#   <READ_1_FASTQ> <READ_2_FASTQ> <SAMPLE_NAME>
#
# WHAT EACH PLACEHOLDER MEANS:
#
# <READ_1_FASTQ>
#   The first raw sequencing file (R1).
#   Example: 7665_001_R1.fastq.gz
#
# <READ_2_FASTQ>
#   The matching second raw sequencing file (R2).
#   Example: 7665_001_R2.fastq.gz
#
#
# <SAMPLE_NAME>
#   A short sample identifier that's common to the files (Example: 7665_001)
#
#
# COMPLETE EXAMPLE:
# bash 03_Read_Quality_Control.sh \
#   7665_001_R1.fastq.gz \
#   7665_001_R2.fastq.gz \
#   7665_001
#
# REQUIRED INPUT FILES:
# 1. 7665_001_R1.fastq.gz
# 2. 7665_001_R2.fastq.gz
#
# EXPECTED OUTPUTS:
# outputs/fastqc_raw/ (FastQC reports)
# outputs/trimmed/7665_001_R1.fastq.gz
# outputs/trimmed/7665_001_R2.fastq.gz
# outputs/trimmed/7665_001.json
# outputs/trimmed/7665_001.html



```
