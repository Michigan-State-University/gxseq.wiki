# Installation
The Genome Suite is a standard Ruby on Rails application. It can be run locally on a mac or linux computer. Deploying a production ruby on rails application is beyond the scope of this document. See http://rubyonrails.org/deploy

To run the application you must have a working ruby interpreter and rubygems installed. We recommend using RVM for environment managment. http://rvm.io/

## Quick start for personal use, testing and development
The following commands will get you up and running. First, download and extract the code, then navigate to the root directory

```bash
# Set up the default configuration files
cp config/settings.yml.sample config/settings.yml
cp config/database.yml.sample config/database.yml
cp config/ldap.yml.sample config/ldap.yml
cp config/sunspot.yml.sample config/sunspot.yml
```

```bash
# Install Gems
bundle install
```

```bash
# set up database tables and default user
rake db:migrate
```
```bash
# start the index server
rake sunspot:solr:start
```

```bash
# start the background job manager
# if you plan to convert wig or bam to bigWig
script/delayed_job start
# or script/delayed_job start -n 4 
# for 4 workers
```

```bash
# start the application server
rails server 
```

Navigate to http://127.0.0.1:3000/ and login with default credentials

user: admin
pass: secret

### Configuration

The application is configured using settings files in the config/ directory. Most setting files are YAML formatted: *.yml. Example files are provided as *.yml.sample. You must create each of the following setting files. Simply copy the sample files for a quick start.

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

### Database Migration
Setting up the database requires running a migration task on the command line.




