# Installation
The Genome Suite is a standard Ruby on Rails application. It can be run locally on a mac or linux computer. Deploying a production ruby on rails application is beyond the scope of this document. See http://rubyonrails.org/deploy

## Requirements
####Ruby
To run the application you must have a working ruby interpreter (ruby-1.9.3) and rubygems installed. We recommend using RVM for environment management. http://rvm.io/

####Gems
The command _bundle install_ will download and compile the rubygems. Some of the rubygems will compile locally to your machine during installation. Most required libraries will be installed by default but commonly missing items include: libpng, sqlite-devel, ncurses-devel and gcc. If you run into errors during this step look closely at the output to see if additional libraries are missing from your system.

**Redhat / CentOS**
```
yum install libpng
yum install sqlite-devel
yum install gcc
yum install ncurses-devel
```
**OSX**

The default compiler on OSX conflicts with the required ruby version and gems. Use RVM to install ruby-1.9.3 and it will automatically install homebrew and gcc46.

Make gcc46 default by adding a symlink and placing it in the PATH env variable. Use the brew command to install missing packages

```
# OSX Mavericks
brew install libpng
# use symlink and PATH to make homebrew/gcc46 default
cd /usr/local/opt/gcc46/bin/
ln -s gcc-4.6 gcc
# Edit ~/.bash_profile - place gcc at beginning of path
PATH=/usr/local/opt/gcc46/bin:$PATH
export PATH
```

####Java
The text indexer is a java application and requires a Java Runtime Environment (JRE).
http://www.oracle.com/technetwork/java/javase/downloads/index.html

## Quick start for personal use
The following commands will get you up and running. First, download and extract the code, then navigate to the root directory

```bash
# Install Gems
bundle install

# Set up the default configuration files
cp config/settings.yml.sample config/settings.yml
cp config/database.yml.sample config/database.yml
cp config/ldap.yml.sample config/ldap.yml
cp config/sunspot.yml.sample config/sunspot.yml

# set up database tables and default user
rake db:migrate
```
```bash
# start the background job manager
script/delayed_job start
# start the index server
rake sunspot:solr:start
# start the application server
rails server 
```

Navigate to http://127.0.0.1:3000/ and login with default credentials

user: admin
pass: secret

### Configuration Details

The application is configured using settings files in the config/ directory. Most setting files are YAML formatted: *.yml. Example files are provided as *.yml.sample. You must create each of the following setting files. Simply copy the sample files for a quick start. More details are provided in the file comments.

- _settings.yml_
Application specific configuration settings are placed in this file including locations for third party binaries and administrator information.

- _database.yml_
The database settings are used to connect to RDBMS for persistent storage. Default settings work with the SQLite database. Options for MySQL, PostgreSQL, Oracle and others are documented by their respective Ruby on Rails adapters.

- _ldap.yml_
If you want to integrate your AD/LDAP user directory you can set that up with ldap.yml. Your user directory will be contacted first with user credentials and should rely on a secure connection. You can have remote users mixed with locally created users. If you are not using directory authentication leave the sample file as is.

- _sunspot.yml_
Sunspot is used to communicate with a Solr instance for text indexing and advanced search queries. The default settings work with a local instance. If you install a production solr instance set the host port and path here.

- _application.rb_
The application will send mail to administrators when errors occur. To register your e-mail update the :exception_recipients line in application.rb to include your e-mail.

### Sunspot Index Details
Apache Solr: http://lucene.apache.org/solr/ is the backend for text searching in the application. It is a Java application that must be running separately on the server.

This application was developed using Solr 3.6.2 and Solr 3.2 or greater is required for all functionality to work.

Text search is performed with the dismax parser. Solr configuration is present in:
/solr/conf/schema.xml(l. 65-75)
- Case insensitive indexing
- Tokens separated on white space, punctuation removed
- 100% of search terms must match (AND)

It is important to secure the solr index server from outside users. Block access to the solr port (default 8982, see solrconfig.xml) 
http://wiki.apache.org/solr/SolrSecurity

Start the index with:
```
rake sunspot:solr:start
```
Rebuild the index with:
```
rake sunspot:reindex
```

### Background Job Details
Some of the long running tasks are sent to Delayed Job: https://github.com/collectiveidea/delayed_job for background processing (bigWig creation)

At least one background worker must be running on the server to process jobs. To start delayed job:
```
script/delayed_job start
```
For multiple workers:
```
script/delayed_job start -n 3
```

### BLAST
When Sequence is loaded a corresponding Blast database can be generated. This database will then be available through the tools->blast interface for custom blast searches.

To enable this feature _:blast_path_ must be set in settings.yml.
The blast_path/ directory must have the following executables:
- formatdb
- blastall

See BLAST help from NCBI for more information:

http://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=Download


### Bedtools
The bedtools utilities will be used to convert Bam datafiles to Bedgraph format.
To enable this feature the bedtools_path must be set in config/settings.yml

The bedtools_path/ directory must have the following executable:
- genomeCoverageBed

For more information about installing and using bedtools see:
http://bedtools.readthedocs.org/en/latest/

### Bio-SQL

This application maintains a Bio-SQL schema to support community interaction. There are several extensions that increase functionality but the core Bio-SQL tables remain. Triggers/Procedures and most constraints are NOT present. This allows for a simpler database agnostic design.

When using ORACLE the oracle schema provided by bio-SQL is NOT used. The standard mySql / Postgresql schema is used throughout.
However, Oracle reserves the use of the word 'comment'; therefore the 'comment' table is converted to the plural form 'comments' when working with an oracle adapter.

SEQFEATURE_QUALIFIER_VALUE.VALUE is a string field with a maximum of 4000 characters.

Left and Right nested set values for Taxon are not maintained during sequence load or default taxonomy load. Use taxonomy:load --nested_set if they are required.

Taxon has an extra 'non_ncbi' column. When custom taxon names are inserted during sequence load, this column is set to 1. These taxon items are ignored during subsequent taxonomy:load runs and will not be deleted or updated.



