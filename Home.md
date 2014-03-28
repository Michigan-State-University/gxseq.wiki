## Administrator Documentation

[Installation and Configuration] (install-config)

[Adding new Assemblies] (sequence)

[Loading samples (Bam/Wig/VCF)](samples)

[Adding Blast Databases] (blast)

[Adding custom annotations] (custom-anno)

[CLC Pipeline for RNA-Seq] (clc-rna-seq)

[Adding a new Solr instance (tomcat)] (new-tomcat-solr)

[Loading ChIP-Seq peak data](peaks) TODO

[Integrating with KBase Storage] (kbase) TODO

## General Process for New Data
1. Load Sequence
    - taxonomy:find
    - sequence:load
2. Load Concordance Set for new Assembly
    - concordance:load
3. Identify/Create BlastDatabase
    - assembly:list
    - blast:list_db
    - blast:create_db
4. Load Blast Report
    - blast:create_run
5. Restart After blast report load (cache needs reset)
    - touch tmp/restart.txt
6. Dump blast database
    - sequence:dump_features
    - formatdb -i file -p F -o T  (in lib/data/blastdb)
7. Load Samples
    - group:list
    - sample:create
    - expression:load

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




