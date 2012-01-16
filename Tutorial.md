*This tutorial assumes **CaPSID** has been installed by following the either the [[Quick Setup|Quick Setup]] or the [[Installation Guide|Installation]].*

*For simplicity, we will assume that all components are installed locally on the users' computer. However, if the **CaPSID** Wep Application has been installed on different computer, `localhost` will need to be replaced with your web server's address `http://yourserver:8080/capsid`.*

**CaPSID** (Computational Pathogen Sequence IDentification) is a comprehensive bioinformatics platform for identifying, querying and visualizing both exogenous and endogenous pathogen nucleotide sequences in tumor genomes and transcriptomes. 

The **CaPSID** platform has three components as shown in figure 1: 

1. A computational pipeline written in Python for executing digital subtraction.
2. A core MongoDB database for storing reference sequences and alignment results.
3. A web application for visualizing and querying data. 

![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/capsid_figure1.png)

Figure 1 - CaPSID Components.

The purpose of this tutorial is to take users from creating a project and loading sequencing data with CaPSID's web application, to analyzing and visualizing aligned reads (or hits) across pathogen genomes. 

**This tutorial contains the following four sections:**

**Section A** - Starting the CaPSID web application and logging in for the first time
 
**Section B** - Creating projects and loading samples

**Section C** - Running the CaPSID Pipeline

**Section D** - Viewing Data using the web interface

## Section A - Starting the CaPSID web application and logging in for the first time
### 1. Open the Web App in your Browser
Open your web browser and enter `http://localhost:8080/capsid` into the location bar.

![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/capsid-url.png)

### 2. Logging In
If logging in for the first time the user will need to log in as *admin* using the following credentials:

**Login ID:** *admin*  
**Password**: *admin*

![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/capsid-login.png)

**Note:** *If users are using LDAP they will need to make sure that they are in the **capsid** group.*

### 3. Adding a New User *(Optional)*
If you have setup your [[Configuration file|Creating a Configuration File]] to use an email or LDAP server you can now add a new user:  

Click on the `Access Control` menu item to enter the Administration area:

 ![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/access-control.png)

Click on ![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/adduser.png) and enter your user details into the popup:

![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/adduserpopup.png)

Select ![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/adduser.png) and the new user will be added to the list of users.

If you selected `Use LDAP for Authorization` you will need to use your LDAP credentials to login, otherwise an email will be sent to the provided address (ie. username@company.org) containing your username and a generated password. You can now logout and log back in using these credentials, or stay logged in as *admin* .
 
### Deleting a User
To remove a user you first need to make sure you are logged in with *admin level* permissions.

Click on the `Access Control` menu item to enter the Administration area:

 ![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/access-control.png)

Select the user you wish to delete from the list of users to go their user page.  

Click on ![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/edituser.png) to access their details.   

At the bottom of the page you can **permanently** remove the user by clicking ![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/deluser.png)


## Section B - Creating projects and loading samples 

*Before running the **CaPSID**'s pipeline the user first needs to create a project under which all of the samples (and their meta-data) are stored. In addition to adding samples the user needs to provide alignment information for each sample including the type of aligner, sequencing and platform used.*  

*As an example in this tutorial we will use a simulated dataset that we have built by combining short read sequences from a real human transcriptome sample with sequences sampled from 10 viral genomes. For more information about the simulated dataset used in this tutorial see our [[Guide to aligning RNA seq data|Guide to aligning RNA seq data]].*

### 1. Adding a Project

Select `Projects` from the navigation menu.

![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/proj-list.png)

Click ![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/createproj.png) and enter the following project details into the dialog box:

![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/createprojpopup.png)

After creating the project, you can select it from the list to be taken to the project's details page. From here you can edit the project's details and add samples and alignments.

### 2. Adding a Sample
From the project's details page you can add a new sample to the project by clicking on 
![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/addsample.png) and entering the following details:

![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/addsamplepopup.png)

The sample we will appear in the `Samples` tab and the ![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/addalign.png) button will active. We can now use this to add an alignment.

### 3. Add Alignment
Click ![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/addalign.png) and enter the following details:

![Image](https://github.com/capsid/capsid/raw/master/wiki/images/tutorial/addalignpopup.png)

After the project, sample and alignment have been created you can continue to **Section C**, where you will learn how to load alignment records for the sample created as described above using **CaPSID**'s pipeline.

## C. Running the CaPSID Pipeline
**CaPSID**'s pipeline implements a computational approach known as *digital subtraction*, which subtracts known human short read sequences from human samples leaving candidate non-human sequences to be aligned against known pathogen reference sequences. In order to execute the *digital subtraction* **CaPSID** needs two BAM files for each sequenced sample. The first BAM file should contain sample's reads aligned to a pathogen genome(s) and a second BAM file should contain reads aligned to a human reference genome.

**Note:** *The choice of the short read aligner algorithm is up to the user, however the aligner should be able produce files in the SAM/BAM format with the option that multiple alignment locations for individual reads are reported.* 

For more details on how to use the Pipeline, see our [[Examples|Pipeline Examples]]

**To run the pipeline the user will first need to execute following steps:**

1.  Download Demo data
2.  Configure the pipeline
3.  Add Genomes to the database
4.  Load alignment records into the database
5.  Generate the statistics

### 1. Download Demo data
For this tutorial the user will need to download the compressed demo data that we have made available from [here](http://dl.dropbox.com/u/xxxxxx/caspid-demo.tgz) or by entering the following commands in the terminal:

    $ wget http://dl.dropbox.com/u/xxxxxxxx/caspid_demo.tgz
    $ tar xvf caspid-demo.tar.gz
    $ cd capsid-demo

The following files should be contained in the download:

    human_genome.gbff                        Human Genomes without sequence Data
    nova_a1.sample.sortedBycoord.bam         Human BAM file
    nova_a1.sample.sortedBycoord.bam.bai     Human BAM index
    simu_merge_sortedBycoord.bam             Virus BAM file
    simu_merge_sortedBycoord.bam.bai         Virus BAM index

### 2. Configure the pipeline 
Since the pipeline is being run for the first time, you should run the `capsid configure` now to create the config and log files for **CaPSID** and setup your MongoDB database with the required indexes and javascript functions. Make sure to enter the correct information for your MongoDB server:

    $ capsid configure
    Please enter the settings for your MongoDB server:
    Host [localhost]: 
    Port [27017]: 
    Database [capsid]: 
    Username [capsid]: 
    Password: 
    Adding Indices...
    Adding JavaScript...
    Done!

**Note:** *If CaPSID cannot find user's  MongoDB server, the user will recieve an error similar to this:*

    AutoReconnect: could not connect to localhost:27017: [Errno 111] Connection refused

The user should make sure to have the IP address right and that MongoDB is running and accepting connections.

The user can find additional information in the created log and configuration files in his ``~/.capsid`` folder.

### 3. Add Genomes to the database 
CaSPID's database is for now empty and the user will have to populate it with genomes of his choice. **Note that CaPSID for now can only process files in the GenBank format.** In this tutorial the user will have to download viral genomes from NCBI and extract it to a folder of his choice as shown below: 

    $ wget ftp://ftp.ncbi.nih.gov/refseq/release/viral/viral.1.genomic.gbff.gz
    $ gunzip viral.1.genomic.gbff.gz

The user can now use CaPSID's ``gbloader`` to add viral genomes and their features to the database:

    $ capsid gbloader viral.1.genomic.gbff
    16:16:44 Scanning GenBank File viral.1.genomic.gbff
    16:16:44 Getting list of Genomes from the Database
    16:17:31 Adding Genomes...
    16:17:33 3959 Genomes found, 3959 new Genomes added.
    16:17:33 Adding Features...
    16:17:45 190804 Features added successfully!
    16:17:45 Adding Sequences...
    16:18:03 3959 Sequences added successfully!

Note that both the human and pathogen reference genomes are necessary for the execution of the digital subtraction.

The next step for the user is to load the human genome in the database using ``gbloader``:

    $ capsid gbloader human-genomes.gbff

Note: The user can create a fasta reference files from genomes stored in the database by using the CaPSID's **fasta** command as shown below:

    $ capsid fasta 

### 4. Load alignment records into the database 
To execute the digital subtraction the user will need to run CaPSID's ``subtraction`` command on Virus and Human BAM files that were downloaded in step 1 of this section. The user will need to use the alignment name that he/she has created in the above section B step 3 under ``name``. 
   
    $ capsid subtraction -d nova_al.virus.sortedBycoord.bam nova_al.human.sortedBycoord.bam simulated --lookup_method custom custom --lookup_file lookup.csv lookup.csv --lookup_column accession accession
    21:31:25 Finding mapped alignments in the Xeno BAM file...
    21:31:25 Entering _parse_xeno
    21:31:25 Scanning Xeno BAM file...
    21:31:38 Exiting _parse_xeno
    21:31:38 Updating database for reads that hit a gene...
    21:31:38 Finding mapped/unmapped alignments in the Human BAM file...
    21:31:38 Entering _parse_human
    21:31:38 Scanning Human BAM file...
    21:32:05 Exiting _parse_human
    21:32:05 Updating database for reads that map in both Xeno and Human...
    21:32:05 Total mapped alignments found in Xeno BAM file: 142428
    21:32:05 Total mapped alignments found in Human BAM file: 4711
    21:32:05 Total mapped alignments added to database: 147139
    21:32:05 Xeno reads that hit a gene ("mapsGene":1): 16991
    21:32:05 Reads that map in Xeno and Human: 5952
    21:32:05 Intersecting unmapped alignments added to database: 0

Note: If both the mapped and unmapped reads are to be added to the database use the optional argument: `--fetch_unmapped' in the command line above, otherwise only mapped reads will be added to the database.

### 5. Generate the statistics  
The user can now generate the table of statistics for the simulated dataset by running the CaSPID's ``statistics`` command and making sure that he/she specifies the project name as specified in section B step 1 under Label (in this case Label: simu)

    $ capsid statistics simu
    16:42:18 Calculating the statistics for Simulated
    16:42:36 Updating Genome collection to show which samples hit the genome...

## D. Viewing Data
The user can now view records stored in CaPSID by clicking on http://localhost:8080/capsid 

To view the statistics table of all the hits across viral genomes the user can click in the Projects table in column "Name" on "Simulated" that will lead him to the table of statistics ("Stats") of hits across all of the genomes. The user can use the "Stats" table to rank genomes hit by using any of the four metrics that were calculated by CaPSID for each genome (Hits on Genomes, Hist on Genes, Genome Coverage, Average Gene Coverage and Max Gene Coverage).

### Browsing across significantly hit genomes 
In the "Stats" table the user can click on any genome of his choice under "Links" or "Accession", this should lead him to the table of statistics for that genome, when clicking on "Map with JBrowse" the user can examine the distribution of reads (or hits) across the genome's sequence for any given sample.
***

     