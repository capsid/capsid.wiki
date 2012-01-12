The purpose of this tutorial is to guide users from the raw FASTQ files produced by the sequencer to obtaining aligned short reads to human and non-human (pathogen) references in the sequence Alignment/Map (SAM) report format. In this tutorial we will consider Illumina single end reads although most of this tutorial applies to pair end reads as well. 

### FASTQ format
The FASTQ format stores four lines of information for each read. The first line begins with a "@" character followed by a read identifier, the second line consists of basis called by the sequencer (an N in the sequence means that a call by the sequencer could not be made for that base), the third line starts with a '+' character usually followed by a read identifier, the fourth line contains quality scores (or Q scores) for each base call. Each sequencer might have its own definition of quality scores, usually quality scores refer to Phred quality scores Q, which are logarithmically related to the base-calling error probabilities P (i.e P is the probability that the corresponding base call is incorrect) as shown in eq.1 below:

    Q = -10log_10(P) (1) 

In order to keep the size of FASTQ files small the Q score is rounded to the nearest integer and then converted to the ascii character corresponding to that integer, thus only ascii characters appear on the fourth line for each read in a FASTQ file.

In this tutorial we will use our simulated FASTQ file 'complete_set.fq':

    $ cd /PATH_TO_SIMULATED_DATA/reads/
    $ head -n 8 complete_set.fq

    @SRR222175.1 HWI-EAS382:1:1:11:660 length=65 
    CGTTTATGGTCGGAACTACGACGGTATCTGATCGTCTGCGAACCCCCGCGTTCCGTCCTTGATTA 
    +SRR222175.1 HWI-EAS382:1:1:11:660 length=65 
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% 
    @SRR222175.2 HWI-EAS382:1:1:11:605 length=65 
    TGGGAGGACTACACCTTGCTGTTCTTTTTTTTATTTTTCTTTTTTGTTTTTTTTTTTGTTTGTTT 
    +SRR222175.2 HWI-EAS382:1:1:11:605 length=65 
    B599=/1>>;:;1@?>=6B99;:??<><>8<4.4<952(0>>>@;328>9/9%%%%%%%%%%%%% 

### Aligner
There is a number of algorithms to chose from for aligning short reads against a reference. We chose in this tutorial to use the Novoalign algorithm (Novocraft Technologies, http://www.novocraft.com/main/index.php) based on its ability to align reads with both mismatches and gaps, its speed and ease of use. 

Reads with too many low quality base positions are not aligned by the algorithm. For the purpose of quality control and read filtering we use Novoalign's default calculation on the minimum number of high quality base positions for the alignment to be attempted. All the reads for which the alignment was attempted are kept for further analysis.

Novoalign will attempt to align short reads against a specified pre-built index constructed from some reference genome. 

### Building a non-human reference genome
The non-human reference genome can be built using ``capsid fasta`` command (see Creating a Fasta file in [[Examples|Examples]]) that will create the ``genomes.fa`` fasta file:

    $ capsid fasta
    $ mv genomes.fa /PATH_TO_PATHOGEN_GENOMES/

### Building a human reference genome
The human reference genome can be downloaded from http://hgdownload.cse.ucsc.edu/goldenPath/hg19/bigZips/hg19.2bit then a utility program, twoBitToFa (available from the src tree), can be used to extract .fa file(s) from this file.  See also: http://hgdownload.cse.ucsc.edu/admin/exe/linux.x86_64/

In order to make the human genome more complete a human splice junction library can be built using the Useq set of tools as explained below:

1) Download Useq from http://useq.sourceforge.net/ unpack and install

2) Download the gene information file from http://hgdownload.cse.ucsc.edu/goldenPath/hg19/database/knownGene.txt.gz    

3) Produce a fasta file with junction information (i.e. junctions_hg.fa) using Useq

    $ java -jar /PATH_TO_USEQ/USeq_7.8.3/Apps/MakeSpliceJunctionFasta -s 64 -f /PATH_TO_HUMAN_GENOME/ -u /PATH_TO_HUMAN_GENES/knownGene.txt -r /PATH_TO_HUMAN_GENOME/junctions_hg.fa

Note the -s parameter which is set to one less than the read length. -s tells the
algorithm how many bases to take on either side of the splice junction. 

4) Combine the human reference genome fasta file with the junctions_hg.fa

    $ cat hg19.fa junctions_hg.fa > hg19_junctions.fa

### Build a human reference index for novoalign using hg19_junctions.fa and novoalign's novoindex 

    $ cd /PATH_TO_HUMAN_GENOME
    $ /PATH_TO_NOVOALIGN/novoindex hg19_junctions.nix ./hg19_random_with_junctions.fa

### Build a non-human reference index for novoalign using genomes.fa and novoalign's novoindex

    $ cd /PATH_TO_PATHOGEN_GENOMES
    $ /PATH_TO_NOVOALIGN/novoindex genomes.nix genomes.fa

## Simulated dataset

We have created a simulated dataset by combining short read sequences from a real human transcriptome sample (which can be downloaded from [here](http://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?cmd=viewer&m=data&s=viewer&run=SRR222175)) with 10000 short read sequences simulated from 10 viral genomes.

The compressed simulated FASTQ file (574MB) can be downloaded from [here](http://dl.dropbox.com/u/12013999/simulated_set.fq.gz). 

### Align simulated short reads against a human reference using novoalign and set the output file to the SAM format
    $ /PATH_TO_NOVOALIGN/novoalign -d /PATH_TO_HUMAN_GENOME/hg19_junctions.nix -f /PATH_TO_SIMULATED_DATA/reads/simulated_set.fq -o SAM -r Random > human.sam

### Align simulated short reads against the pathogen reference using novoalign and set the output file to the SAM format  
    $ /PATH_TO_NOVOALIGN/novoalign -d /PATH_TO_PATHOGEN_GENOMES/genomes.nix -f /PATH_TO_SIMULATED_DATA/reads/simulated_set.fq -o SAM -r All > pathogen.sam

Note that here we use **-r All** argument which tells novoalign to report all reads with multiple alignment locations

## Converting SAM to BAM format

In this section we will show how to convert files in the SAM format to Binary alignment/Map (BAM) format.  

Here we will show how to convert the pathogen.sam to pathogen.bam.

To do this we first need to index reference sequences in the FASTA format using samtool's **faidx** which will generate a genomes.fa.fai indexed reference file.

    $ /PATH_TO_SAMTOOLS/samtools faidx genomes.fa

we can now convert a SAM to BAM as shown below:

    $ /PATH_TO_SAMTOOLS/samtools view -bh -t genomes.fa.fai -o pathogen.bam pathogen.sam

Note that in case @SQ header lines are present in pathogen.sam the same conversion could be done as shown below

    $ /PATH_TO_SAMTOOLS/samtools view -bhS -o pathogen.bam pathogen.sam


## Converting SAM to BAM using PICARD 
Note that @SQ header lines need to be present in the sam file     

    $ java -jar /PATH_TO_PICARD/SamFormatConverter.jar INPUT=pathogen.sam OUTPUT=pathogen.bam


## Collapsing BAM files

Some datasets may contain a large number of PCR duplicates after the alignment phase. PCR duplicates are reads that arise from the same parent molecule throughout the course of many PCR cycles, because they align to the exact same location and have identical sequences these reads are uninformative and could potentially bias the analysis. PCR duplicates can be removed from a datasets using Picard's command line tool MarkDuplicates (http://picard.sourceforge.net/command-line-overview.shtml#MarkDuplicates) as we show below.

In case where a single sample produces several BAM files these (BAM) files need to be merged first before they are collapsed.

## using samtools

Merging of several bam files into a single merged.bam file is done using the following samtools' commands:

    $ /PATH_TO_SAMTOOLS/samtools merge merged.bam file_1.bam file_2.bam ... file_n.bam

before the collapsing step the merged.bam file will first need to be sorted by chromosomal coordinates 

    $ /PATH_TO_SAMTOOLS/samtools sort merged.bam merged.sorted

and sorted alignment need to be indexed using samtools' command **index**

    $ /PATH_TO_SAMTOOLS/samtools index merged.sorted.bam

In order to remove PCR duplicates we use MarkDuplicates Picard's http://picard.sourceforge.net/index.shtml command-line tool. 

    $ java -jar /PATH_TO_PICARD/MarkDuplicates.jar INPUT=merged.sorted.bam OUTPUT=merged.sorted.marked.bam METRICS_FILE=duplicateMETRICS.txt REMOVE_DUPLICATES=true ASSUME_SORTED=true VALIDATION_STRINGENCY=LENIENT

## using PICARD 

Merging and ordering (according to coordinates) of several bam files into a single reorder_merge.bam file is done using the following PICARD's commands:

    $ java -jar /PATH_TO_PICARD/MergeSamFiles.jar INPUT=file_1.bam INPUT=file_2.bam INPUT=file_3.bam ... INPUT=file_n.bam OUTPUT=reorder_merge.bam SORT_ORDER=coordinate  

In order to remove PCR duplicates we use MarkDuplicates Picard's http://picard.sourceforge.net/index.shtml command-line tool. 

    $ java -jar /PATH_TO_PICARD/MarkDuplicates.jar INPUT=reorder_merge.bam  OUTPUT=reorder_merge_dupl_marked.bam METRICS_FILE=duplicateMETRICS.txt REMOVE_DUPLICATES=true ASSUME_SORTED=true VALIDATION_STRINGENCY=LENIENT


 