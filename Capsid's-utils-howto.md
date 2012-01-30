CaPSID provides a convenient set of utilities for manipulating both FASTQ and BAM files:

##1. Filtering of reads prior to alignment 
##2. Removal of PCR duplicates (after alignment) 
##3. Intersecting sets of unmapped reads  

***

##1. Filtering of reads prior to alignment 

CaPSID includes a command-line script for manipulating FASTQ files that allows the filtering of low quality reads and the removal of duplicates before alignment to reference sequences. The filtering is based on two parameters set by the user, the Phred quality threshold and the number of base pairs allowed below that threshold. 

  $ capsid qfilter -h    
  
usage: capsid qfilter [-h] [-l int] [-f fastq_format] [-t DIR] [-q | -d]
                      single [pair] threshold

Quality Filter

Example

        capsid qfilter single_end.fastq 20

        capsid qfilter pair_end1.fastq pair_end2.fastq 20

positional arguments:

     single                   single-end or first pair-end fastq file
     pair                     second pair-end fastq file
     threshold                quality threshold

optional arguments:

     -h, --help            show this help message and exit

     -l int, --limit int   Maximum number of bases allowed under quality
                           threshold [default is 3]
     -f fastq_format, --format fastq_format
                        Sanger style FASTQ files which encode PHRED qualities
                        using an ASCII offset of 33. Solexa/Illumina style
                        FASTQ files (from pipeline version 1.3 to 1.7) which
                        encode PHRED qualities using an ASCII offset of 64
                        {[sanger], illumina}

     -t DIR, --temp DIR    temp dir used for sorting

     -q, --quiet           set logging output to ERROR

     -d, --debug           set logging output to DEBUG

***
 
##2. Removal of PCR duplicates (after alignment)

Some datasets may contain a large number of PCR duplicates after the alignment phase. PCR duplicates are reads that arise from the same parent molecule throughout the course of many PCR cycles, because they align to the exact same location and have identical sequences these reads are uninformative and could potentially bias the analysis. 

In order to remove PCR duplicates we use MarkDuplicates Picard's http://picard.sourceforge.net/index.shtml command-line tool. 

    $ java -jar /PATH_TO_PICARD/MarkDuplicates.jar INPUT=reorder_merge.bam  OUTPUT=reorder_merge_dupl_marked.bam METRICS_FILE=duplicateMETRICS.txt REMOVE_DUPLICATES=true ASSUME_SORTED=true VALIDATION_STRINGENCY=LENIENT

***

##3. Intersecting sets of unmapped reads  

CaPSID allows users to execute digital subtraction on the genome by genome basis. For each genome CaPSID will produce a set of unmapped reads in FASTQ format. CaPSID provides a utility script that allows users to find the intersection (i.e reads that are in common) between these sets of unmapped reads. The intersection set can then be used in further analysis such as for example _de novo_ assembly. 

     capsid intersect -h

     usage: capsid intersect [-h] [-t DIR] [-q | -d] F [F ...]

Intersection - Example
    
     capsid intersect f1.fastq f2.fastq f3.fastq

positional arguments:

     F                   list of fastq files

optional arguments:

     -h, --help          show this help message and exit

     -t DIR, --temp DIR  temp dir used for sorting

     -q, --quiet         Set logging output to ERROR

     -d, --debug         Set logging output to DEBUG




