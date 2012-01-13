To run the pipeline directly, without using the bash alias, simply replace ``capsid`` with ``/PATH_TO_CAPSID/bin/capsid`` in the following examples. This might be useful if you are running the pipeline on a cluster.

## Configure
### Adding parameters on the command line
If you want to automate the configuration you can add the parameters directly to the command line:

    $ capsid configure --host localhost --port 27010 --database capsid --username db_user --password db_pass

## Gbloader

`gbloader` will load genomes and features (genes, cds) found in **.gbff** files.

### Loading a GenBank file
```
$ capsid gbloader viral.1.genomic.gbff 
12:03:51 Scanning GenBank File viral.1.genomic.gbff
12:09:07 3984 Genomes found, 3984 new Genomes added.
12:09:07 191707 Features added successfully!
12:09:07 3984 Sequences added successfully!
```
 
### Loading multiple GenBank files 
```
$ capsid gbloader viral.1.genomic.gbff adeno_viruses.gbff
12:13:03 Scanning GenBank File viral.1.genomic.gbff
12:18:20 3984 Genomes found, 3984 new Genomes added.
12:18:20 191707 Features added successfully!
12:18:20 3984 Sequences added successfully!
12:18:20 Scanning GenBank File adeno_viruses.gbff
12:18:23 31 Genomes found, 29 new Genomes added.
12:18:23 1508 Features added successfully!
12:18:23 29 Sequences added successfully!
```

## Fasta
### Creating a Fasta file
By default the created fasta file will include all non-human genomes:
```
$ capsid fasta
12:28:16 Found 4013 genomes.
12:37:55 genomes.fa created.
$ ls -lh genome.fa
85M 2012-01-13 12:37 genomes.fa
$ head genome.fa
>gi|15078713|ref|NC_003038.1| Invertebrate iridescent virus 6, complete genome.
GGGCCCTAATGGTGTAGTACGGAAATGTGTCGTTGTTTCTCTTTAACAAAAGGAACCGTTCTCTTCTTGTATTTTTATCA
GGTTGAGGAGCCCTGTCTTCTACAGATATGTCAAGTTTCTTTTGGACCGTGTTTACTTTTTGGAGAACATCATCAACTCT
CTCCAAAAGTTCATTGTTTTGGTCTAAAAGATCATTATTTTCGTGTCTTATGTCTTTGATTTCTACGCCCATAGAGCGAA
GCATATTGTGTGATTCAATTAACATATTTTCTTGCCTGTGATTTGTTATTTTCATATCTTCCATCATTAATCTAAGATCC
AACATTTCTCTTGACATAGTTTCTTTCTCCCTTTTTTGAAAAAGGGTTGTATATTGTGCATATAATCTTATTAGTTCTTC
CATTTTTATGTAATATCGTTTGATAATGTCGGCGTTTTTAGTATTAAGTCTCAACATGGCCATTTTAATATTAAACGGTT
CCATTACTAACCATTTTGATGAAGCTATTGCTCCTTTGTGTGGAAGAAGAGTCATTTCTTCTTTTATGGATGGATACAGT
TCTATTTCGTTGTCGGTATGTTTTAATTGTTTATATGGTATTTTATTTCGTTTCAGCATATCGATAAACTTTTGTTTCTG
GTTTGAATCCTCTCCTTCATAACCAAACCATTCTAAAACCACTCTACCTAGATGGGTAGAGTGATTATTAACCATGACTT
```

You can narrow the search by specifying *taxonomy*, *organism*, ReqSeq Accession or GenInfo Identifier:

    $ capsid fasta --organism 'Human adenovirus 19'
    16:17:01 Found 1 genomes
    16:17:01 Output genomes in Fasta format...
    16:17:01 Done.

### Subtraction
    $ capsid subtraction -h
    usage: capsid subtraction [-h] [--lookup_method M M] [--lookup_file F F]
                                [--lookup_column C C] [--lookup_separator S S]
                                [--fetch_unmapped | --fetch_only_unmapped]
                                [-q | -d]
                                xeno human align
    
    BAM Alignment Loader
    
    Example:
            capsid subtraction xeno_file.bam ref_file.bam alignmentName
    
    positional arguments:
      xeno                  Xeno BAM File
      human                 Human BAM File
      align                 Alignment Name from Database

    optional arguments:
      -h, --help            show this help message and exit
      --fetch_unmapped      Flag to save unmapped reads
      --fetch_only_unmapped
                            Flag to save ONLY unmapped reads
      -q, --quiet           Set logging output to ERROR
      -d, --debug           Set logging output to DEBUG

    Options for the lookup file.:
      Format: --lookup_option xeno_option human_option

      --lookup_method M M   Methods used to map BAM Genome Ids to the DB
                            {[default], fasta, custom}
      --lookup_file F F     Files needed for Genome ID mapping
      --lookup_column C C   Database Column to be compare for Genome ID mapping
      --lookup_separator S S
                            Separator values - escape using a backslash(\)

#### Mapped/Unmapped

#### Subtracting BAM files with Fasta header
    $ capsid subtraction xeno.bam human.bam align --lookup_method fasta fasta

#### Subtracting BAM files with custom headers
    $ capsid subtraction xeno.bam human.bam align --lookup_method custom custom --lookup_file lookup.csv lookup.csv --lookup_column accession accession --lookup_separator \; \;

#### Subtracting BAM files with different headers
    $ capsid subtraction xeno.bam human.bam align --lookup_method fasta custom --lookup_file None lookup.csv --lookup_column None accession --lookup_separator None \;

### Statistics
    $ capsid statistics -h
    usage: capsid statistics [-h] [-q | -d] P [P ...]

    Statistics

    Example
    	    capsid statistics proj_label_one proj_label_two

    optional arguments:
      -h, --help   show this help message and exit
      -q, --quiet  Set logging output to ERROR
      -d, --debug  Set logging output to DEBUG

    Project Select:
      Select which project(s) to update by passing the project label(s)

      P            Project Label from Database

#### Statistics for multiple projects
    $ capsid statistics project1 project2