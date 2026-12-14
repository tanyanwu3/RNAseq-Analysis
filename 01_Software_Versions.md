# 01 — Software Versions

```bash
#!/usr/bin/env bash
# The first line is a shebang: it tells the operating system to locate Bash
# through env and use it to interpret the script. It must remain the first line.

# 01 Software Versions: this is to verify/install the specific software required for the downstream analyses

# Stop if a command fails or an unset variable is used.
# Explanation 1:
# The set command changes Bash's execution rules. -e generally exits when a command fails (Bash has exceptions to -e)
# -u treats use of an unset variable as an error.
# -o pipefail makes a pipe report failure if any command in it fails, not just the last command. These options help avoid a misleading record.
set -euo pipefail

# Create a directory for the version records.
# Explanation 2:
# mkdir means make directory (create a folder)
# -p creates missing parent folders and does not states nothing if the folder already exists.
# "outputs" is where the records below will be saved.
mkdir -p outputs

# Save the versions of the available command-line tools (activate the relevant environment first).
# Explanation 3:
# Curly braces group commands, and semicolons separate them
# FastQC, fastp and SAMtools accept --version, while featureCounts uses -v. BWA prints its introductory information when invoked without a subcommand
# "|| true" prevents a nonzero status from stopping the script.
# The final > creates or overwrites software_versions.txt and 2>&1 sends the output there too. This records current versions.
{ fastqc --version; fastp --version; bwa || true; samtools --version; featureCounts -v; } > outputs/software_versions.txt 2>&1

# Record the current Conda environment if Conda is available.
# Explanation 4:
# if begins a conditional statement.
# command -v conda checks whether Bash can find the Conda command; its exit status indicates success or failure.
# /dev/null discards text, and 2>&1 also discards error output in this case.
# "then" begins the commands that run only if the check succeeds.
if command -v conda >/dev/null 2>&1; then

  # Export package versions and builds from the active environment.
  # Explanation 5:
  # Conda is an environment and package manager required for the analyses.
  # "conda list --explicit" records package builds and source locations in the active environment
  # ">" saves or overwrites the named file.
  conda list --explicit > outputs/conda_explicit.txt

# Finish the environment export.
# Explanation 6:
# "fi" closes the if block. If Conda was unavailable, the optional export was skipped; otherwise the export has finished.
# The two possible output files are software_versions.txt and conda_explicit.txt.
fi




# HOW TO RUN THIS SCRIPT:
#
# bash 01_Software_Versions.sh
#
# REQUIREMENTS:
# The software being checked must already be installed and accessible in the active environment.



```
