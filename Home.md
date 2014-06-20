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
3. Load BLAST reports
    - [blast:create_db](blast)
    - [blast:create_run](blast#loading-blast-reports)
4. Setup BLAST GUI
    - [sequence:dump_features](blast#blast-user-interface)
    - formatdb -i file -p F -o T  (in lib/data/blastdb)
5. Load Samples
    - [concordance:load](samples)
    - [sample:create](samples#loading-samples)
    - [expression:load](samples#loading-expression)
6. Restart
    - touch tmp/restart.txt