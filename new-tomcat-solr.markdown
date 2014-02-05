# New Solr Instance (glbrc03.bch.msu.edu)

Making a new instance in tomcat.

Copy all files from the example directory to new instance

     /opt/solr/example/solr

New Instance will be installed to:

     /opt/solr/new_x/solr

Make sure that tomcat user owns the solr folder.
 
```bash
sudo chown tomcat:tomcat /opt/solr/new_x/solr
```

Remove the old index data

```bash
rm -r  /opt/solr/new_x/solr/data/
```

Change the data location in solrconfig.xml

```bash

vi /opt/solr/new_x/solr/conf/solrconfig.xml
```

```
# ~ line 68  <datDir>
 <dataDir>${solr.data.dir:/opt/solr/example/solr/data}</dataDir>
 # change to
 <dataDir>${solr.data.dir:/opt/solr/new_x/solr/data}</dataDir>
```
Create new tomcat config

```bash
 cp /opt/solr/new_x/solr/solr-example.xml /opt/solr/new_x/solr/new-x.xml
 vi new_x.xml
```

```
# Change
  docBase="/opt/solr/example/solr/apache-solr-3.6.2.war"
  value="/opt/solr/example/solr"
```

Add context to Tomcat

```bash
 su tomcat
 cd $CATALINA_HOME/conf/Catalina/localhost/
 ln -s /opt/solr/new_x/solr/new-x.xml
```

Check out the web interface

   host.msu.edu/new-x/

Use tomcat manager to stop/start/reload

   host.msu.edu/manager/


 





