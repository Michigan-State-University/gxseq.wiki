# Managing Blast Databases


## Loading A Blast Database

The Blast Database can be linked to Blast Reports from Assemblies and allows users to run custom blasts.
It can be created through the admin UI or command line with:

	thor blast:create_db --link 'www.outside_url.com/sequence/direct/link/' --abbreviation 'blast_db2' --description 'New Blast database' --taxon_id 444

You can list stored databases to get more information

	thor blast:list_db


## Loading Blast Reports

Blast Reports can be added to the features of an assembly. They are tied to a Blast Database. They also need an assembly_id and the type of feature. Blast reports from the same sequence database are grouped together and loaded as a Blast Run.

	thor blast:create_run blast.xml --assembly_id 3 --feature_type 'mRNA' -b 2

If the id's in a blast file do not match the locus tags in the database, supply a concordance file
	
	--concordance 

You can list stored runs to get more information

	thor blast:list_run
	