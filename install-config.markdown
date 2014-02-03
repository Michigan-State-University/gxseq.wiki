# Installation
The Genome Suite is a standard Ruby on Rails application. It can be run locally on a mac or linux computer. Deploying a production ruby on rails application is beyond the scope of this document. See http://rubyonrails.org/deploy

## Quick start for personal use, testing and development

First, download and extract the code, then navigate to the root directory

### Configuration

The application is configured using settings files in the config/ directory. Most setting files are YAML formatted: *.yml. Example files are provided as *.yml.sample. You must create each of the following setting files. Simply copy the sample files for a quick start.

- _settings.yml_
Application specific configuration settings are placed in this file including locations for third party binaries and administrator information.

- _database.yml_
The database settings are used to connect to RDBMS for persistent storage. Default settings work with the SQLite database. Options for MySQL, PostgreSQL, Oracle and others are documented by their respective Ruby on Rails adapters.

- _ldap.yml_
If you want to integrate your AD/LDAP user directory you can set that up with ldap.yml. Your user directory will be contacted first with user credentials and should rely on a secure connection. You can have remote users mixed with locally created users. If you are not using directory authentication leave the sample file as is.

- sunspot.yml
Sunspot is used to communicate with a Solr instance for text indexing and advanced search queries. The default settings work with a local instance. If you install a production solr instance set the host port and path here.

- application.rb
The application will send mail to administrators when errors occur. To register your e-mail update the :exception_recipients line in application.rb to include your e-mail.





