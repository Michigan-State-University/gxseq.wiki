## Administrator Documentation

[Installation and Configuration] (install-config)

[API Access] (api)

#### Loading Data
[Adding new Assemblies] (sequence)

[Adding samples (Bam/Wig/VCF)](samples)

[Adding Blast Reports] (blast)

[Adding custom annotations] (custom-anno)
***
[CLC Pipeline for RNA-Seq] (clc-rna-seq)



## General Process for New Data
1. Load Sequence
    - [sequence:load](sequence)
2. Load Concordance Set for new Assembly (if needed)
    - [concordance:load](samples)
3. Load BLAST reports
    - [blast:create_db](blast)
    - [blast:create_run](blast#loading-blast-reports)
4. Dump blast database
    - [sequence:dump_features](blast#blast-user-interface)
5. Format BLAST db for GUI
    - formatdb -i file -p F -o T  (in lib/data/blastdb)
6. Load Samples
    - [sample:create](samples)
    - [expression:load](samples)
5. Restart
    - touch tmp/restart.txt

## Common Commands

Print bam Names in Dir

```bash
NAMES=$(find ./dir/ -name "*bam" | xargs)
```

Get SubString of name

```bash
${string:start:length}
```

Split directory off name

```bash
SUBSTR=`echo $x |cut -d '/' -f 8`
```

Load Multiple Samples and Expression

```bash	
	LIBS="one two three";  	//All sample names minus '.bam' '.csv'
	ASM_ID=1001;  			//Assembly id
	CONCORD_ID=1001;		//Sample concordance id
	CONCORD_FILE=concordance.txt; //Concordance file for expression
	
	for x in $LIBS; do echo $x; thor sample:create -t RnaSeq -n $x -a $ASM_ID -c $CONCORD_ID -g "admin" -f Bam:./$x.bam; thor expression:load ./$x.csv -e $x -a $ASM_ID -f 'Mrna' -q 4 -c 5 -n 2 -h -d $CONCORD_FILE --no_index; done
```

Run a blastx

	blastall -p blastx -d /data/blastdb/swissprot -i contigs.fasta -e 10e-10 -o uniprot.xml -v 25 -b 25 -a 8 -m 7 -V F -f 14 -F "m S" &



