# 06 — Gene Counting

```bash
#!/usr/bin/env bash
# The first line is a shebang: it tells the operating system to locate Bash through env and use it to interpret the script. It must remain the first line.

# Generic quantification template.
# Explanation 1:
# set configures Bash error handling. -e generally stops on failure, -u rejects unset variables, and pipefail reports failures inside pipelines. The following guard is an additional explicit check.
set -euo pipefail

# Require explicit confirmation of historical settings before generating a count table.
# Explanation 2:
# This is a confirmation gate.
# ${VAR:-no} substitutes no when the variable is empty or unset; [[ ... == yes ]] compares strings.
# "||" executes the error block if the check fails.
# echo writes the message,
# ">&2" directs the message to standard error, and exit 1 terminates with a failure status.
[[ "${CONFIRMED_COUNT_SETTINGS:-no}" == yes ]] || { echo 'Review original count header and version first.' >&2; exit 1; }

# Supply matching GTF, output filename, and a list of BAM files.
# Explanation 3:
# $1 and $2 are positional arguments.
# The ":?" form requires nonempty values.
# "GTF" stores the annotation path and "OUT" stores the output path.
GTF="${1:?matching GTF}"; OUT="${2:?output path}"

# Remove the first two arguments so the remaining arguments are the BAM file paths.
# Explanation 4:
# shift 2 removes the first two positional arguments (GTF and OUT) and renumbers the rest.
# Afterward the remaining positional arguments represent the existing BAM alignment file paths rather than the GTF annotation or output name.
shift 2

# Record the installed version before counting.
# Explanation 5:
# The "-v" argument asks featureCounts to display its version.
# The historical notes have an unresolved version-dependent counting convention
featureCounts -v

# Require a library orientation derived from the original records (0, 1, or 2).
# Explanation 6:
# This assignment requires an already supplied, nonempty orientation setting. (Refer to orientation file output from 05_Alignment_Quality_Control)
# The ":?" syntax reports an error if the variable is missing.
STRAND="${STRAND:?verified orientation flag}"

# Select the feature type and gene identifier attribute recorded in the annotation.
# Explanation 7:
# These variables store the feature and grouping labels from the documented annotation settings. Each uses the :? guard for a nonempty input.
# The ".gtf" genome file contains the type of genomic feature described by each entry (e.g gene) and the genomic attribute (e.g gene_id)
FEATURE="${FEATURE:?verified feature type}"; ATTRIBUTE="${ATTRIBUTE:?verified grouping attribute}"

# Preserve original -p syntax.
# Explanation 8:
# This is the unchanged original syntax template.
# featureCounts summarizes aligned records into a count table.
# "-p", "-s", "-t" and "-g" represent the recorded pairing, strand, feature and grouping options respectively
# -a and -o name the annotation and output respectively
# "$@" passes each remaining argument separately.
# No new flags or assumptions have been added. See PROVENANCE.md before any use.
featureCounts -p -s "$STRAND" -t "$FEATURE" -g "$ATTRIBUTE" -a "$GTF" -o "$OUT" "$@"





# HOW TO RUN THIS SCRIPT:
#
# CONFIRMED_COUNT_SETTINGS=yes \
# STRAND=<STRAND_VALUE> \
# FEATURE=<FEATURE_TYPE> \
# ATTRIBUTE=<GENE_ATTRIBUTE> \
# bash 06_Gene_Counting.sh \
#   <GTF_FILE> \
#   <OUTPUT_FILENAME> \
#   <BAM_FILE_1> \
#   <BAM_FILE_2> \
#   <BAM_FILE_3>
#
# EXAMPLE USING STEPHEN'S RECORDED SETTINGS:
#
# CONFIRMED_COUNT_SETTINGS=yes \
# STRAND=2 \
# FEATURE=gene \
# ATTRIBUTE=gene_id \
# bash 06_Gene_Counting.sh \
#   GCF_000732965.1_ASM73296v1_genomic.gtf \
#   edl_empty_counts.txt \
#   7665_001_sorted.bam \
#   7665_002_sorted.bam \
#   7665_003_sorted.bam




```
