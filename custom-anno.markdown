# Custom Annotation

Several tasks are available to add customized annotations using csv or tab delimited files.

## Add annotations using blast hit ID

Get the Assembly Id

        thor assembly:list

Get the BlastRun id

        thor blast:list_run

Fix the Tair defs to remove unwanted parts

        thor blast:fix_tair -a $ASM_ID -b $BLAST_RUN_ID

Add Transcription Factor tag

        thor blast:annotate lib/data/datf.id_locus -a TransFactor -b $BLAST_RUN_ID

Add Lipid Gene annotations

```bash
 thor annotation:tag_blast lib/data/tair_lipid_master_list.csv -a Protein -o 'Ohlrogge Lab' -h -c 2 -i 1 -b  $BLAST_RUN_ID
 thor annotation:tag_blast lib/data/tair_lipid_master_list.csv -a Family -o 'Ohlrogge Lab' -h -c 3 -i 1 -b $BLAST_RUN_ID
 thor annotation:tag_blast lib/data/tair_lipid_master_list.csv -a 'Pathway Name' -o 'Ohlrogge Lab' -h -c 4 -i 1 -b $BLAST_RUN_ID
 thor annotation:tag_blast lib/data/tair_lipid_master_list.csv -a 'Pathway ID' -o 'Ohlrogge Lab' -h -c 5 -i 1 -b $BLAST_RUN_ID
 thor annotation:tag_blast lib/data/tair_lipid_master_list.csv -a 'Subcellular location' -o 'Ohlrogge Lab' -h -c 6 -i 1 -b $BLAST_RUN_ID
```

Re-index Features

        thor assembly:reindex