# Sample Data

## Concordance Sets
You are required to choose a concordance set for every sample. The concordance set allows aliasing between database IDs and file IDs. Database IDs are generated during assembly creation and may not always match sample file IDs. For example, an E.Coli sequence loaded from genbank files with accession U0096 may not match your sample's BAM file if it used the id 'MT203' instead.

A default concordance set will be created with database IDs. If your sample data does not match these IDs, you need to load a new Concordance Set. These are created from simple tab-delimited file format with one line per sequence and two columns: OutsideSampleId	DatabaseAccession

If you used the --prefix option when loading sequence the task will generate a concordance file. Do not forget to load this concordance file.

First find out the assembly id for your species / strain / version

	thor assembly:list
		
Then add a concordance set to the assembly. Give it an appropriate name

	thor concordance:load sequence_file.fa.concordance --assembly_id 2 --name "labIds"

You can list stored concordance sets to get more information

	thor concordance:list

## Loading Samples

Samples can be loaded through the UI or command line.

To use thor you must supply a sample type, unique name, assembly_id and concordance_set_id

	thor sample:create --data Bam:path/to/myfile.bam --name "sample_1" --type RnaSeq --assembly_id 3 --concordance_set_id 5
	
You can also add a description or group name

	--description "tissue dpa" --group "MyGroup"

## Loading Expression

Expression data for a sample is loaded from the command line. The sample must already exist and there must be annotations
with a locus_tag on the sample's bioentry. The loader expects 3 columns. Id, Count, and Normalized Count. They can be tab or comma delimited.

Supply the command with the expression file and sample name or ID.
	
	thor expression:load sample_1.csv --sample sample_1 --assembly_id 3

If the ids in the file don't match locus tags in the database supply a concordance file
	
	-d csv_concordance

Expression will work on Gene annotations by default. To use a different annotation supply use:

```	
-f "mRNA"
```
	
By default the columns are id, count, unique count and normalized count in order (1,2,3,4). You can supply custom columns with -i, - c, -q, and -n. Id and normalized count are required, to leave -c or -q empty supply a 0. 

```	
 -i 1 -c 4 -q 0 -n 2
```
	
Add the -h flag to note a header that needs skipping. And use the --no-index flag to skip indexing (for bulk loads)

```	
 -h --no_index
```

