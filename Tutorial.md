_This tutorial assumes **CaPSID** has been installed by following the either the [[Quick Setup|Quick Setup]] or the [[Installation Guide|Installation]]._

_For simplicity, we will assume that all components are installed locally on the users' computer. However, if the **CaPSID** Wep Application has been installed on different computer, `localhost` will need to be replaced with your web server's address `http://yourserver:8080/capsid`._

**CaPSID** (Computational Pathogen Sequence IDentification) is a comprehensive bioinformatics platform for identifying, querying and visualizing both exogenous and endogenous pathogen nucleotide sequences in tumor genomes and transcriptomes. 

The **CaPSID** platform has three components as shown in figure 1: 

1. A computational pipeline written in Python for executing digital subtraction.
2. A core MongoDB database for storing reference sequences and alignment results.
3. A web application for visualizing and querying data. 

![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/capsid_figure1.png)

Figure 1 - CaPSID Components.

The purpose of this tutorial is to take users from creating a project and loading sequencing data with CaPSID's web application, to analyzing and visualizing aligned reads (or hits) across pathogen genomes. 

**This tutorial contains the following four sections:**

**Section A** - [Starting the CaPSID web application and logging in for the first time](#A)
 
**Section B** - [Creating projects and loading samples](#B)

**Section C** - [Running the CaPSID Pipeline](#C)

**Section D** - [Viewing Data using the web interface](#D)

## <a name="A">Section A - Starting the CaPSID web application and logging in for the first time</a>
### 1. Open the Web App in your Browser
Open your web browser and enter `http://localhost:8080/capsid` into the location bar.

![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/capsid-url.png)

### 2. Logging In
If logging in for the first time the user will need to log in as *admin* using the following credentials:

**Login ID:** *admin*  
**Password**: *admin*

![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/capsid-login.png)

**Note:** _If users are using LDAP they will need to make sure that they are in the **capsid** group._

### 3. Adding a New User *(Optional)*
If you have setup your [[Configuration file|Creating a Configuration File]] to use an email or LDAP server you can now add a new user:  

Click on the `Administration` menu item to enter the Administration area:

 ![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/access-control.png)

Click on ![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/adduser.png) and enter your user details into the popup:

![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/adduserpopup.png)

If you selected `Use LDAP for Authorization` you will need to use your LDAP credentials to login, otherwise an email will be sent to the provided address (ie. username@company.org) containing your username and a generated password. You can now logout and log back in using these credentials, or stay logged in as *admin* .
 
### Deleting a User
To remove a user you first need to make sure you are logged in with *admin level* permissions.

Click on the `Administration` menu item to enter the Administration area:

 ![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/access-control.png)

Select the user you wish to delete from the list of users by clicking on their username.  

At the bottom of the page you can **permanently** remove the user by clicking ![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/deluser.png)


## <a name="B">Section B - Creating projects and loading samples</a>

_Before running the **CaPSID**'s pipeline the user first needs to create a project under which all of the samples (and their meta-data) are stored. In addition to adding samples the user needs to provide alignment information for each sample including the type of aligner, sequencing and platform used._

As an example in this tutorial we will use a simulated dataset that we have built by combining short read sequences from a real human transcriptome sample with sequences sampled from 10 viral genomes. For more information about the simulated dataset used in this tutorial see our [[Guide to aligning RNA seq data|Guide to aligning RNA seq data]].

### 1. Adding a Project

To add a project, sample or alignment using a command line make sure to configure CaPSID before as shown [here](#configure).


**Using the command line:** 
 
    $ capsid project --name Simulated --desc 'Simulated Dataset' simu 
    14:54:03 Project simu added successfully to the database

**Using CaPSID's WebApp:**

Select `Projects` from the navigation menu.

![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/proj-list.png)

Click ![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/createproj.png) and enter the following project details into the dialog box:

![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/createprojpopup.png)

After creating the project, you can select it from the list to be taken to the project's details page. From here you can edit the project's details and add samples and alignments.

### 2. Adding a Sample

**Using the command line:** 

    $ capsid sample  --desc 'Simulated Sample' --role 'CASE'  --source 'P' --cancer 'CANCER' SIMU001 simu
    14:59:59 Sample SIMU001 has been added to simu

**Using CaPSID's WebApp:**

From the project's details page you can add a new sample to the project by clicking on 
![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/addsample.png) and entering the following details:

![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/addsamplepopup.png)

The sample we will appear in the `Samples` tab, select it by clicking on its name and we can add an alignment.

### 3. Add Alignment
**Using the command line:** 

    $ capsid alignment --aligner 'ALIGNER' --platform 'PLATFORM' --type 'TYPE' simulated SIMU001 simu
    15:03:46 Alignment simulated has been added to simu/SIMU001

**Using CaPSID's WebApp:**

Click ![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/addalign.png) and enter the following details:

![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/addalignpopup.png)

After the project, sample and alignment have been created you can continue to **Section C**, where you will learn how to load alignment records for the sample created as described above using **CaPSID**'s pipeline.

## <a name="C">Section C. Running the CaPSID Pipeline</a>
**CaPSID**'s pipeline implements a computational approach known as *digital subtraction*, which subtracts known human short read sequences from human samples leaving candidate non-human sequences to be aligned against known pathogen reference sequences. In order to execute the *digital subtraction* **CaPSID** needs two BAM files for each sequenced sample. The first BAM file should contain sample's reads aligned to a pathogen genome(s) and a second BAM file should contain reads aligned to a human reference genome.

**Note:** _The choice of the short read aligner algorithm is up to the user, however the aligner should be able produce files in the SAM/BAM format with the option that multiple alignment locations for individual reads are reported._ 

For more details on how to use the Pipeline, see our [[Examples|Pipeline Examples]]

**To run the pipeline the user will first need to execute following steps:**

1.  Download Demo data
2.  Donwload Taxa
3.  Configure the pipeline
4.  Add Genomes to the database
5.  Load alignment records into the database
6.  Generate the statistics

### 1. Download Demo data
For this tutorial the user will need to download the compressed demo data that we have made available from [here](http://dl.dropbox.com/u/477908/capsid_demo.tgz) or by entering the following commands in the terminal:

    $ wget http://dl.dropbox.com/u/477908/capsid_demo.tgz
    $ tar xvf capsid_demo.tgz

The following files should be contained in the download:

    human_genome.gbff                        Human Genomes without sequence Data
    viral.1.genomic.gbff                     Viral Genomes from NCBI
    nova_a1.sample.sortedBycoord.bam         Human BAM file
    nova_a1.sample.sortedBycoord.bam.bai     Human BAM index
    simu_merge_sortedBycoord.bam             Virus BAM file
    simu_merge_sortedBycoord.bam.bai         Virus BAM index

**For more information about the simulated dataset used in this tutorial see our** [[Guide to aligning RNA seq data|Guide to aligning RNA seq data]]

### 2. Download Taxa from NCBI
Make a directory called taxon

    $ mkdir taxon
    $ cd taxon
    $ wget ftp://ftp.ncbi.nlm.nih.gov/pub/taxonomy/gi_taxid_nucl.dmp.gz
    $ wget ftp://ftp.ncbi.nlm.nih.gov/pub/taxonomy/taxdump.tar.gz   
    $ gunzip *

### 3. <a name="configure">Configure the pipeline</a> 
Since the pipeline is being run for the first time, you should run `capsid configure` now to create the config and log files for **CaPSID** and setup your MongoDB database with the required indexes and javascript functions. Leave the value blank to accept the defaults, otherwise make sure to enter the correct information for your MongoDB server:

    $ capsid configure
      Please enter the settings for your MongoDB server:
      Host [localhost]: 
      Port [27017]: 
      Database [capsid]: 
      Username [none]: 
      Password [none]: 
      10:52:31 Setting up MongoDB...
      10:52:31 Adding Indices...
      10:52:31 Adding Project Index
      10:52:31 Adding Sample Indices
      10:52:31 Adding Alignment Index
      10:52:31 Adding Genome Indices
      10:52:31 Adding Feature Indices
      10:52:31 Adding Mapped Indices
      10:52:31 Adding User Index
      10:52:31 Adding Role Index
      10:52:31 Adding UserRole Index
      10:52:31 Adding Statistics Index
      10:52:31 Seeting a project for background models
      10:52:31 Project for background models added successfully to the database
      10:52:31 Done!

**Note:** _If **CaPSID** cannot connect to the Database server during configuration you will receive the following error:_

    AutoReconnect: could not connect to your.dbserver.org:27017: [Errno -5] No address associated with hostname

Make sure you have entered the correct host and port for MongoDB and that it is running and accepting connections.

Additional information is output to the **CaPSID** log files location in the `~/.capsid/` folder.

### 4. Add Genomes to the database 
Before loading sample data, **CaSPID**'s database will first have to be populated with genome data.

**Note:**  *CaPSID can only process files in the GenBank format.*

The following examples use the `viral.1.genomic.gbff` and `viral.genomic.refstat` found as shown below, for the latest NCBI genomes [download](ftp://ftp.ncbi.nih.gov/refseq/release/viral/) viral genomes in *GenBank* (gbff) format from NCBI and extract them to a folder on your local computer: 

    $ wget https://dl.dropboxusercontent.com/u/12013999/capsid/viral.1.genomic.gbff.gz
    $ wget https://dl.dropboxusercontent.com/u/12013999/capsid/viral.genomic.fna.refstat.gz
    $ gunzip *

Note: to generate the viral.genomic.refstat file we provide a [perl script] (https://dl.dropboxusercontent.com/u/12013999/capsid/readscan_ref_stats.pl) that needs as input a [FASTA] (https://dl.dropboxusercontent.com/u/12013999/capsid/viral.genomic.fna.gz) file with all the viral reference sequences contained in the viral.1.genomic.gbff file. 

You can now run `capsid gbloader` to add viral genomes and their features to the database:

    $ capsid gbloader viral.1.genomic.gbff human_genomes.gbff
    10:30:54 Scanning GenBank File viral.1.genomic.gbff
    10:34:02 3984 Genomes found, 3984 new Genomes added.
    10:34:02 191707 Features added successfully!
    10:34:02 3984 Sequences added successfully!
    10:34:02 Scanning GenBank File human_genomes.gbff
    10:34:13 25 Genomes found, 25 new Genomes added.
    10:34:13 50 Features added successfully!
    10:34:13 1 Sequences added successfully!

Build the taxon table in the data-base:
     
    $ capsid taxonomy /PATH_TO_TAXON_DIR/taxon/
    11:48:12 Loading taxonomy names: ./taxon/names.dmp
    11:48:25 Loading taxonomy nodes: ./taxon/nodes.dmp
    11:58:20 Adding parent index
    11:58:38 Calculating nested set values
    12:41:27 Adding left index
    12:41:44 Retrieving all the viral taxa
    12:41:51 Total number of viral taxa: 125097
    12:41:51 Loading viral genome identifiers
    13:41:16 Finished Loading viral genome identifiers
    13:41:17 Calculating nested set values for genomes
   

*Both the human and pathogen reference genomes are necessary for the execution of the digital subtraction.*

FASTA reference files can be created from the genomes stored in the database using **CaPSID**'s `fasta` command:

    $ capsid fasta
    12:28:16 Found 3984 genomes.
    12:37:55 genomes.fa created.

### 5. Load alignment records into the database 
To execute the digital subtraction you will need to run `capsid subtraction` on the Virus and Human BAM files that were downloaded in step 1 of this section. You will need to enter the alignment name used when creating an alignment in **Section B** step 3 (*simulated* in the example): 

**Note:** *This step will require ~3GB of available RAM* 

    $ capsid subtraction simu_merge_sortedBycoord.bam nova_al.sample.Read1.0.sorted.bam simulated --sample SIMU001 --project simu
    10:42:59 Finding alignments in Xeno BAM file...
    10:42:59 Inserting mapped alignments from Xeno BAM file...
    10:43:52 Finding alignments in Reference BAM file...
    10:44:00 Inserting mapped alignments from Reference BAM file...
    10:44:42 Updating reads that map in both Xeno and Reference...
    10:44:43 Total mapped alignments found in Xeno BAM file: 143794
    10:44:43 Total mapped alignments found in Reference (only for Refs stored in the db) and Xeno BAM files: 4700
    10:44:43 Total mapped alignments added to database: 148494
    10:44:43 Xeno reads that hit a gene ("mapsGene":1): 19265
    10:44:43 Reads that map to Xeno with unique Read IDs: 17511
    10:44:43 Reads that map to both Xeno and Reference with unique Read IDs : 5956


**Note:** If you desire to calculate the genome relative abundance (GRA):

    $ export READSCAN_TAXON='/PATH_TO_TAXON_DIR/taxon/'
    $ export READSCAN_PATHOGEN_REF='/PATH_TO_DIR/viral.genomic.fna.refstat'
    $ capsid subtraction -gra simu_merge_sortedBycoord.bam nova_al.sample.Read1.0.sorted.bam simulated --sample SIMU001 --project simu
    15:17:42 Finding alignments in Xeno BAM file...
    15:17:43 Inserting mapped alignments from Xeno BAM file...
    15:24:51 Finding alignments in Reference BAM file...
    15:25:24 Inserting mapped alignments from Reference BAM file...
    15:26:32 Outputting the set of reads mapping to Xeno only for GRA calculation
    15:26:32 Temporary directory: ./
    15:26:32 Sorting ./simulated.vg.mapped.sam
    15:26:39 Sorting ./simulated.hg.mapped.txt
    15:26:40 Output directory: /home/user/capsid
    15:26:41 Calculating genome relative abundance...
    15:26:41 perl -I /home/user/capsid/capsid-pipeline/capsid/lib /home/user/capsid/capsid-pipeline/capsid/readscan.pl stats -R /home/user/capsid/viral.genomic.refstat -T /home/user/capsid/taxon/ /home/user/capsid/pathogen.sam.gz
    15:28:03 Genome relative abundance finished...
    15:28:03 Updating reads that map in both Xeno and Reference...
    15:28:07 Total mapped alignments found in Xeno BAM file: 143794
    15:28:07 Total mapped alignments found in Reference (only for Refs stored in the db) and Xeno BAM files: 4700
    15:28:07 Total mapped alignments added to database: 148494
    15:28:07 Xeno reads that hit a gene ("mapsGene":1): 26340
    15:28:07 Reads that map to Xeno with unique Read IDs: 17511
    15:28:07 Reads that map to both Xeno and Reference with unique Read IDs: 5956

### 6. Generate the statistics  
The statistics can now be generated for the simulated dataset by running `capsid statistics` and specifying the project label used in **Section B** step 1 (*simu* in the example):

    $ capsid statistics simu
    13:40:54 Calculating statistics for project: simu
    13:41:10 Updating Genome collection to show which samples hit the genome...
    13:41:11 Done.

## <a name="D">Section D. Viewing Data using the web interface</a>
You can now view the data stored in **CaPSID** by returning to `http://localhost:8080/capsid` in your web browser. 

To view the statistics table of all the hits across viral genomes, you can click in the Projects table in column *Name* on *Simulated* that will to the table of statistics (*Stats*) of hits across all of the genomes. The *Stats* table can be used to rank genomes by using any of the metrics that are calculated by **CaPSID**: Hits on Genomes, Hits on Genes, Genome Coverage, Average Gene Coverage and Max Gene Coverage.

### Browsing across significantly hit genomes 
In the *Stats* table the user can click on any genome of his choice under *Links* or *Accession*, this should lead him to the table of statistics for that genome, when clicking on *Map with JBrowse* the user can examine the distribution of reads (or hits) across the genome's sequence for any given sample.