CaPSID provides a convenient set of utilities for manipulating both FASTQ and BAM files. This includes a command-line script for manipulating FASTQ files that allows the filtering of low quality reads and the removal of duplicates before alignment to reference sequences. The filtering is based on two parameters set by the user, the Phred quality threshold and the number of base pairs allowed below that threshold. 





CaPSID also allows users to manipulate BAM files through the Java-based Picard software \cite{Picard},} and provides a utility script that combines before digital subtraction steps (such as merging, indexing and removal of PCR read duplicates) into a single command-line operation.