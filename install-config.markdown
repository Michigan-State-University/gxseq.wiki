# Installation
The Genome Suite is a standard Ruby on Rails application. It can be run locally on a mac or linux computer. Deploying a production ruby on rails application is beyond the scope of this document. See http://rubyonrails.org/deploy

## Quick start for personal use, testing and development

First, download and extract the code, then navigate to the root directory

### Configuration

The application is configured using settings files in the config/ directory. The settings files are YAML formatted: *.yml. Example files are provided as *.yml.sample. You must create each of the following setting files. Copy the sample file to start.

- settings.yml
Application specific configuration settings are placed in this file including locations for third party binaries and administrator information.

    - test1
        -testsub
    -test2

        -test8

- database.yml
The database settings are used to connect to RDBMS for persistent storage. Default settings work with the SQLite database and require no modification. Options for MySQL, PostgreSQL, Oracle and others are documented by their respective Ruby on Rails adapters.




