# 05 — Alignment Quality Control

```bash
#!/usr/bin/env bash
# The first line is a shebang: it tells the operating system to locate Bash
# through env and use it to interpret the script. It must remain the first line.


# Generic alignment QC template.
# Explanation 1:
# set configures Bash to generally stop on failure, reject unset variables and report failure within pipelines. This protects the reporting workflow from some unnoticed command errors.
set -euo pipefail

# Supply an existing BAM and its matching annotation.
# Explanation 2:
# The first three positional arguments are assigned to BAM, GTF and SAMPLE.
# ${n:?message} requires nonempty values.
# BAM is an existing sorted alignment file, GTF is the associated annotation file, and SAMPLE is an output label.
BAM="${1:?sorted BAM}"; GTF="${2:?matching GTF}"; SAMPLE="${3:?sample identifier}"

# Create a directory for the QC outputs.
# Explanation 3:
# mkdir -p creates the QC subfolder and any missing parent folder (alignment_qc directory in output directory).
mkdir -p outputs/alignment_qc

# Save mapped and unmapped read counts.
# Explanation 4:
# flagstat is a SAMtools reporting command that summarizes alignment-record flags. # The quoted BAM variable supplies the input path.
# ">" sends the report to a text file whose name incorporates SAMPLE.
samtools flagstat "$BAM" > "outputs/alignment_qc/${SAMPLE}_flagstat.txt"

# Save per-reference-sequence alignment counts.
# Explanation 5:
# idxstats produces counts grouped by reference sequence.
# ">" writes the output to the named text file.
samtools idxstats "$BAM" > "outputs/alignment_qc/${SAMPLE}_idxstats.txt"

# Convert matching transcript annotation into genePred format with the documented UCSC utility.
# Explanation 6:
# "conda run" executes a command inside a named environment;
# "-n ucsc" names the environment.
# gtfToGenePred converts an annotation representation to genePred.
# The existing -ignoreGroupsWithoutExons option omits groups without exons. The next two arguments are input and output paths
conda run -n ucsc gtfToGenePred -ignoreGroupsWithoutExons "$GTF" outputs/alignment_qc/genes.genePred

# Convert genePred records to BED format for the orientation check.
# Explanation 7:
# The second UCSC utility converts genePred records into BED - another tabular representation of genomic intervals.
# "conda run -n" selects the same environment. The first path is the existing input and the second is the generated output.
conda run -n ucsc genePredToBed outputs/alignment_qc/genes.genePred outputs/alignment_qc/genes.bed

# Determine the library orientation empirically and retain the report.
# Explanation 8:
# The RSeQC utility reports read orientation relative to the supplied annotation.
# conda run -n rseqc selects the named environment;
# -r supplies the BED and -i the BAM.
# ">" saves its report using the sample label.
conda run -n rseqc infer_experiment.py -r outputs/alignment_qc/genes.bed -i "$BAM" > "outputs/alignment_qc/${SAMPLE}_orientation.txt"




# HOW TO RUN THIS SCRIPT:
#
# bash 05_Alignment_Quality_Control.sh \
#   <BAM_FILE> <GTF_FILE> <SAMPLE_NAME>
#
# WHAT EACH PLACEHOLDER MEANS:
#
# <BAM_FILE>
#   The sorted BAM file containing aligned reads.
#   Example: outputs/bam/7665_001.bam
#
# <GTF_FILE>
#   The annotation file matching the reference genome.
#   Example: GCF_000732965.1_ASM73296v1_genomic.gtf
#
# <SAMPLE_NAME>
#   A short identifier that'll be used to label the results.
#   Example: 7665_001
#
#
# COMPLETE EXAMPLE:
# bash 05_Alignment_Quality_Control.sh \
#   outputs/bam/7665_001.bam \
#   GCF_000732965.1_ASM73296v1_genomic.gtf \
#   7665_001
#
# REQUIRED INPUT FILES:
# 1. outputs/bam/7665_001.bam
# 2. GCF_000732965.1_ASM73296v1_genomic.gtf
#
# EXPECTED OUTPUTS:
# outputs/alignment_qc/7665_001_flagstat.txt
# outputs/alignment_qc/7665_001_idxstats.txt
# outputs/alignment_qc/genes.genePred
# outputs/alignment_qc/genes.bed
# outputs/alignment_qc/7665_001_orientation.txt



```
