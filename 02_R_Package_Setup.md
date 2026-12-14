# 02 — R Package Setup

```r
# 02 R Package Setup

# Install the Bioconductor package manager only when missing.
# Explanation 1:
# "requireNamespace" checks whether the named package can be loaded, but doesn't attach it to the search path. It will give TRUE or FALSE depending on whether the package is available and can be loaded
# "quietly=TRUE" suppresses the routine loading messages that come alongside it
# "if" runs install.packages only if BiocManager cannot be loaded. BiocManager is the package manager for Bioconductor.
if (!requireNamespace("BiocManager", quietly = TRUE)) install.packages("BiocManager")

# Install DESeq2 only if it is not already installed; do not replace a historical working version.
# Explanation 2:
# This conditional checks whether DESeq2 is available.
# The :: operator accesses install directly from the BiocManager package.
# "ask=FALSE" suppresses confirmation for the installation operation.
if (!requireNamespace("DESeq2", quietly = TRUE)) BiocManager::install("DESeq2", ask = FALSE)

# Identify the plotting and reshaping packages required by the documented workflow.
# Explanation 3:
# c combines the three package-name strings into a character vector
# ggplot2 is a graphics package, pheatmap draws heatmaps, and tidyr helps restructure tables.
packages <- c("ggplot2", "pheatmap", "tidyr")

# Install only packages that are absent.
# Explanation 4:
# for repeats the following statement once per value in packages.
# pkg is a temporary variable containing the current package name.
# The "if" condition tests whether that package is available; only missing packages are sent to install.packages.
for (pkg in packages) if (!requireNamespace(pkg, quietly = TRUE)) install.packages(pkg)

# Print the installed DESeq2 version.
print(packageVersion("DESeq2"))

# Print the R version and package information for reproducibility.
# Explanation 6:
# "sessionInfo" reports the running R version, operating platform, attached packages and loaded namespaces.
print(sessionInfo())




# HOW TO RUN THIS SCRIPT:
#
# Rscript 02_R_Package_Setup.R
#
#
# REQUIREMENTS:
# R must already be installed.
#
# PACKAGES:
# BiocManager
# DESeq2
# ggplot2
# pheatmap
# tidyr





```
