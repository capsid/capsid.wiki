To run the pipeline directly, without using the bash alias, simply replace ``capsid`` with ``/PATH_TO_CAPSID/bin/capsid`` in the following examples. This might be useful if you are running the pipeline on a cluster.

### Configure
    $ capsid configure -h
    usage: capsid configure [-h] [--host h] [--port p] [--database db]
                              [--username user] [--password pass] [-q | -d]

    CaPSID Configuration

    Example
	    capsid configure

    optional arguments:
      -h, --help       show this help message and exit
      -q, --quiet      Set logging output to ERROR
      -d, --debug      Set logging output to DEBUG

    MongoDB Settings:
      Values set through the command line will not be prompted for during setup

      --host h         MongoDB Server address
      --port p         Port used to connect to MongoDB
      --database db    Database name used for CaPSID
      --username user  Set Username if needed
      --password pass  Set Password

#### Adding params on the command line
If you want to automate the configuration you can add the parameters directly to the command line:

    $ capsid configure --host localhost --port 27010 --database capsid --username capsid --password capsid

### Gbloader
    $ capsid gbloader -h
    usage: capsid gbloader [-h] [-q | -d] F [F ...]

    GenBank Loader

    Example:
            capsid gbloader gb1.gbff gb2.gbff

    positional arguments:
      F            List of GenBank files

    optional arguments:
      -h, --help   show this help message and exit
      -q, --quiet  Set logging output to WARNING
      -d, --debug  Set logging output to DEBUG

#### Loading Genomes
The ``gbloader`` will load genomes and their features (genes, cds) found in a **.gbff** file:

    $ capsid gbloader adeno_virus.gbff
    16:06:20 Scanning GenBank File adeno_viruses.gbff
    16:06:20 Getting list of Genomes from the Database
    16:06:20 Adding Genomes...
    16:06:20 31 Genomes found, 31 new Genomes added.
    16:06:20 Adding Features...
    16:06:20 1594 Features added successfully!
    16:06:20 Adding Sequences...
    16:06:20 31 Sequences added successfully!

If a genome with the same **gi** already exists in the database it will not be loaded again:

    $ capsid gbloader adeno_virus.gbff
    16:06:24 Scanning GenBank File adeno_viruses.gbff
    16:06:24 Getting list of Genomes from the Database
    16:06:24 Adding Genomes...
    16:06:24 31 Genomes found, 0 new Genomes added.
    16:06:24 No Features found.
    16:06:24 No Sequences found.

### Fasta
    $ capsid fasta -h
    usage: capsid fasta [-h] [--organism O [O ...]] [--taxonomy T [T ...]]
                          [--output F] [-q | -d]
    
    Generate Fasta File
    
    Example
            capsid fasta
    
    optional arguments:
      -h, --help            show this help message and exit
      -q, --quiet           Set logging output to ERROR
      -d, --debug           Set logging output to DEBUG
    
    Query Options:
      --organism O [O ...]  List of organisms to look up
      --taxonomy T [T ...]  List of taxonomy descriptors
      --output F            Path of the created fasta file [./genomes.fa]

#### Creating a Fasta file
By default the created fasta file will include all non-human genomes:

    $ capsid fasta                         
    16:17:01 Found 31 genomes
    16:17:01 Output genomes in Fasta format...
    16:17:01 Done.

You can narrow the search by specifying *taxonomy* or *organism*:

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