# The Pandaseq Module

This module give you the possibility to get the assembly of the forward and reverse reads.

## Module interactions

### Main inputs

* Forward reads: The FASTQ file containing the forward reads. This file will be passed to pandaseq using the -f option.
* Reverse reads: Same as Forwards reads replacing -f by -r.
* Output file: The FASTA file within the assembled reads will be outputted.

### Options

* Algorithm: The algorithm used to merge the forward and reverse reads.
  * Simple bayesian: [https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-13-31]
* Quality threshold: Minimum alignment score to keep the joined read in the output. Correspond to the -t option of pandaseq.
* Out read length: Minimum and maximum length accepted for the outputted reads.
* Reads overlap: Minimum and maximum overlap accepted between the forward and reverse reads.

## References

* Pandaseq github: [https://github.com/neufeld/pandaseq](https://github.com/neufeld/pandaseq)
* Pandaseq publication: [https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-13-31](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-13-31)