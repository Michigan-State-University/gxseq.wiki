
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
	
	for x in $LIBS; do echo $x; thor sample:create -t RnaSeq -n $x -a $ASM_ID -c $CONCORD_ID -g "admin" -f Bam:./$x.bam; thor expression:load ./$x.csv --sample $x -a $ASM_ID -f 'Mrna' -n 6 -q 7 -c 8 -h -d $CONCORD_FILE --no_index; done
```

Run a blastx

	blastall -p blastx -d /data/blastdb/swissprot -i contigs.fasta -e 10e-10 -o uniprot.xml -v 25 -b 25 -a 8 -m 7 -V F -f 14 -F "m S" &


