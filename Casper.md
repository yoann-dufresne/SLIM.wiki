# Casper module

This module give you the possibility to get the assembly of the forward and reverse reads.

## Module interactions

### Main inputs

* Forward reads: The FASTQ file containing the forward reads.
* Reverse reads: The FASTQ file containing the reverse reads.
* Output file: The FASTA file within the assembled reads will be outputted.

### Options

* kmer size:
* Maximal quality difference:
* Maximal mismatch ratio: The maximal ratio of mismatches. A 0.5 ratio will allow one base over two
* Minimal read length: The minimal length of an assembled read.

## References

* Casper website: http://best.snu.ac.kr/casper/index.php
* Casper publication: https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-15-S9-S10