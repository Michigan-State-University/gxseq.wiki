[Installation and Configuration] (install-config)

----------------
General Process for New Data
----------------
Load Sequence
-Identify Species and Load new Assembly (Genome/Transcriptome) =>  taxonomy:find, sequence:load
-Load Concordance Set for new Assembly => concordance:load

If Transcriptome Load Blast
-Identify/Create BlastDatabase => assembly:list, blast:list_db, blast:create_db
-Load Blast Report(s) => blast:create_run
-- Restart Prod After blast report load (Class cache for blasts needs reload)
-dump blast db => sequence:dump_features
--formatdb -i file -p T/F -o T  (in lib/data/blastdb)

Load Samples
-Identify/Create Group => group:list, UI
-Load Samples => sample:create
-load Expression => expression:load

[Adding new Assemblies] (sequence)

[Loading samples (Bam/Wig/VCF)](samples)

[Adding Blast Databases] (blast)

[Loading ChIP-Seq peak data](peaks)

[Integrating with KBase Storage] (kbase)



