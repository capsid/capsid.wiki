To run the pipeline directly, without using the bash alias, simply replace ``capsid`` with ``/PATH_TO_CAPSID/bin/capsid`` in the following examples. This might be useful if you are running the pipeline on a cluster.

* [Configure](#configure)
* [Gbloader](#gbloader)
* [Fasta](#fasta)
* [Subtraction](#subtraction)
* [Statistics](#statistics)

## <a name="#configure">Configure</a>

    usage: capsid configure [-h] [--host h] [--port p] [--database db]
                            [--username user] [--password pass] [-q | -d]

### Configuring the pipeline
Configure the pipeline by entering the appropriate value when prompted, leave the value blank to use the default settings:

    $ capsid configure
    Please enter the settings for your MongoDB server:
    Host [localhost]: your.dbserver.org
    Port [27017]: 
    Database [capsid]:       
    Username [capsid]: 
    Password: 
    16:19:59 Setting up MongoDB...
    16:19:59 Adding Indices...
    16:19:59 Adding JavaScript Functions...
    16:19:59 Done!

If **CaPSID** cannot connect to the Database server during configuration you will receive the following error:

    AutoReconnect: could not connect to your.dbserver.org:27017: [Errno -5] No address associated with hostname
    

### Adding parameters on the command line

If you want to automate the configuration you can add the parameters directly to the command line:

    $ capsid configure --host localhost --port 27010 --database capsid --username db_user --password db_pass

## <a name="gbloader">Gbloader</a>

    usage: capsid gbloader [-h] [--repair] [-q | -d] F [F ...]

`gbloader` will load genomes and features (genes, cds) found in **.gbff** files.

### Loading a GenBank file

    $ capsid gbloader viral.1.genomic.gbff 
    12:03:51 Scanning GenBank File viral.1.genomic.gbff
    12:09:07 3984 Genomes found, 3984 new Genomes added.
    12:09:07 191707 Features added successfully!
    12:09:07 3984 Sequences added successfully!

 
### Loading multiple GenBank files:

    $ capsid gbloader viral.1.genomic.gbff adeno_viruses.gbff
    12:13:03 Scanning GenBank File viral.1.genomic.gbff
    12:18:20 3984 Genomes found, 3984 new Genomes added.
    12:18:20 191707 Features added successfully!
    12:18:20 3984 Sequences added successfully!
    12:18:20 Scanning GenBank File adeno_viruses.gbff
    12:18:23 31 Genomes found, 29 new Genomes added.
    12:18:23 1508 Features added successfully!
    12:18:23 29 Sequences added successfully!

### Overwrite previously loaded genomes

By default **CaPSID** will skip loading genomes that have already been loaded into the database; However, you can force the genomes to be reloaded by using the `--repair` flag:

    $ capsid gbloader viral.1.genomic.gbff
    ...
    3984 Genomes found, 3984 new Genomes added.
    ...
    $ capsid gbloader viral.1.genomic.gbff
    ...
    3984 Genomes found, 0 new Genomes added.
    ...
    $ capsid gbloader viral.1.genomic.gbff --repair
    ...
    3984 Genomes found, 3984 new Genomes added.
    ...

## <a name="fasta">Fasta</a>

    usage: capsid fasta [-h] [--organism O [O ...]] [--taxonomy T [T ...]]
                        [--ref R] [--gi G] [--output F] [-q | -d]

### Creating a Fasta file

By default the created fasta file will include all non-human genomes:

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

You can narrow the search by specifying *Taxonomy*, *Organism*, *ReqSeq Accession* or *GenInfo Identifier*:

    $ capsid fasta --organism 'Human adenovirus 19'
    13:24:50 Found 1 genomes
    13:24:50 genomes.fa created.

### Output to Custom file

By default the output is saved to a file called `genomes.fa`, but this can be changed using the `--output` flag:

    $ capsid fasta --organism 'Human adenovirus 19' --output custom.fa
    13:24:50 Found 1 genomes
    13:24:50 custom.fa created.

## <a name="subtraction">Subtraction</a>

    usage: capsid subtraction [-h] [-p {both,mapped,unmapped}] [-f mapq]
                          [-l file column | -rl file column | -xl file column]
                          [-q | -d]
                          xeno ref align

### Subtracting BAM files

    $ capsid subtraction xeno.bam reference.bam alignment_name_from_db

### Custom Headers
By default **CaPSID** will look for the following sequence identifiers in the BAM header:

    ReqSeq Accession      ref|accession|name
    GenInfo Identifier    gi|digits 

If the BAM file uses custom headers, you will need to provide a lookup file for **CaPSID** to use to match your headers with the correct genomes.

This file should be a comma separate file in the format: `custom_header_id;genome_identifier`

The `genome_identifier` can be either *ReqSeq Accession* or *GenInfo Identifier*:
    
    chr1;224589800
    chr2;224589811
    chr3;224589815
    chr4;224589816
    ...

    chr1;NC_000001
    chr2;NC_000002
    chr3;NC_000003
    chr4;NC_000004
    ...

### Subtracting BAM files with custom headers

When using a lookup file for custom header, **CaPSID** can use either *GenInfo Identifier* or *ReqSeq Accession* : 

    $ capsid subtraction xeno.bam reference.bam alignment_name_from_db -l lookup.csv gi

    $ capsid subtraction xeno.bam reference.bam alignment_name_from_db -l lookup.csv accession

### Subtracting BAM files with different headers

If only one of the BAM files requires the custom headers you can use the flags `-xl` or `-rl` to specify:
 
    Xeno Custom Header
    $ capsid subtraction xeno.bam reference.bam alignment_name_from_db -xl lookup.csv accession
    Reference Custom Header
    $ capsid subtraction xeno.bam reference.bam alignment_name_from_db -rl lookup.csv accession

## <a name="statistics">Statistics</a>

    usage: capsid statistics [-h] [-q | -d] P [P ...]

### Statistics for multiple projects

    $ capsid statistics project1 project2