# Managing Blast Databases


## Loading A BLAST Database

The BLAST Database can be linked to BLAST Reports from Assemblies and allows users to run custom blasts.
It can be created through the admin UI or command line with:

	thor blast:create_db --link "www.outside_url.com/sequence/direct/link/" --abbreviation "blast_db2" --description "New Blast database" --taxon_id 444

You can list stored databases to get more information

	thor blast:list_db

## BLAST User Interface
BLAST Databases are also listed in the BLAST tool for users. This listing is authorized with group privileges. The fasta sequence of this database must be formatted and placed under lib/data/blast_db to allow sequence searches. The blast database attribute 'filepath' defines the name used to find formatted blast databases.

        mv blast_db.fasta lib/data/blast_db
        cd lib/data/blast_db
        formatdb -i lib/data/blast_db -o T -p F (T for protein)

If you don't have a fasta file of genes/proteins you can generate one from a loaded assembly. Use sequence:dump_features to export sequence regions for a specified feature along with definitions in FASTA format.

        thor sequence:dump_features -f 'Gene' -a $ASSEMBLY_ID -o myFile.fasta -d 'description' 

## Loading Blast Reports

Blast Reports can be added to the features of an assembly. They are tied to a Blast Database. They also need an assembly_id and the type of feature. Blast reports from the same sequence database are grouped together and loaded as a Blast Run. If the index is up to date you can add '-u' to speed up the data load.

	thor blast:create_run blast.xml --assembly_id 3 --feature_type "mRNA" -b 2 -u

If the id's in a blast file do not match the locus tags in the database, supply a concordance file
	
	--concordance 

You can list stored runs to get more information

	thor blast:list_run
	