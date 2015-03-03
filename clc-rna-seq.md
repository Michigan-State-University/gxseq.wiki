# CLC RNA-Seq Pipeline
This guide shows an example pipeline to analyze RNA-Seq samples using the CLC-Genomics Workbench. The end results can be loaded directly into the Genome Suite for further investigation.

---

## DeNovo RNA-Seq analysis with CLC (and Trinity)

### 1. Trimming

Import Illumina sequences (100bp, paired end, stranded) to CLC
> File -> Import -> Illumina

Trim Sequence

>NGS Core Tools -> Trim Sequences.
* Use Misc/adapter/TruSeqAdapter
* Remove 5' Terminal nucleotides (6 or 15)
* Discard reads below length (50)

### 2a. Assemble with Trinity

- Export trimmed reads from CLC

- Create a subset for large volume.

```bash
# Export Fastq for each trimmed sample
# Split fastq files into each pair: (use zgrep for compressed fq)
LIBS=\"lib1 lib2\"

#Casava 1.5-1.7: 
@for lib in $LIBS; do grep -A 3 \"1:N\" $lib | grep -v \"^\\-\\-$\" > \"$lib\"_p1.fastq & grep -A 3 \"2:N\" $lib | grep -v \"^\\-\\-$\" > \"$lib\"_p2.fastq & done@
 
#Casava 1.8+: 
@for lib in $LIBS; do grep -A 3 \"/1\" $lib | grep -v \"^\\-\\-$\" | pigz -9 > \"$lib\"_p1.fq.gz & grep -z -A 3 \"/2\" $lib | grep -v \"^\\-\\-$\" | pigz -9 > \"$lib\"_p2.fq.gz & done@
        
#Select 10M reads assuming 4 line fq format
head -40000000 file_p1 > subset_file_p1

#Concatenate left (p1) and right (p2) into two files
cat *_p1 > species_p1.fq
cat *_p2 > species_p2.fq
```

- Start trinity run (stranded) - remove SS_lib_type for non stranded

```bash
 /data/tools/trinityrnaseq_r2013-02-25/Trinity.pl --seqType fq --JM 30G --left left.fastq --right right.fastq --SS_lib_type RF --output trinity --CPU 6 --min_kmer_cov 2 > run.log 2>&1 &
```

- Gather stats ( contig n50 )

```bash
 /data/tools/trinityrnaseq_r2013-02-25/util/TrinityStats.pl trinity/Trinity.fasta
```

### 2b. Assemble with CLC

- Re-import Subset or use full dataset

- Run Denovo Assembly

>De Novo Sequencing -> De Novo Assembly.
* word length: 54
* map reads back to contigs

### 3. Clustering

cluster assembly to reduce redundancy

```bash
/data/tools/cd-hit-v4.5.4-2011-03-07/cd-hit-est -i Trinity.fasta -o Trinity_clustered.fasta -c .95 -n 8
```

### 4. Mapping

- Import any samples not used in Assembly and Trim

- Import Standard Fasta of Transcriptome From CLC or Trinity. Cluster first.

- Run RNA-Seq to map and quantify.

> Transcriptomics Analysis -> RNA-Seq Analysis -> RNA-Seq Analysis
* reference without annotations
* Maximum number of hits: 10

### 5. Generate Functional Annotations using Blast Sequence similarity

1. Export Contigs as fa

2. Run Blast for annotation. Export as xml. 

```bash
#Use TAIR for green plants
blastall -p blastx -d /data/blastdb/TAIR10_pep_20101214.fasta -i contigs.fasta -e 10e-10 -o tair10.xml -v 25 -b 25 -a 8 -m 7 -V F -f 14 -F "m S" &
#Uniprot is good too, or maybe NR nucleotide
blastall -p blastx -d /data/blastdb/swissprot -i contigs.fasta -e 10e-10 -o uniprot.xml -v 25 -b 25 -a 8 -m 7 -V F -f 14 -F "m S" &
```

### 6. Prepare data for Genome Suite import



3. Export all mappings as .bam and .csv

4. Add MD tags to bam files and sort output

```bash
samtools calmd -u -b $lib.bam Trinity_clustered.fasta | samtools sort - - > $lib_sorted.bam
```

Now you a ready to  [Load Sequence Data] (sequence)
And then you can [Load Your Samples](samples)
And [Load Your Blast Results](blast)

---

### Reference Genome Analysis
If an annotated genomic reference is available the process is simplified.

#### 1. Setup the reference

Download the sequence from NCBI using CLC or import a genbank or fasta/gff to build a reference sequence with annotations. CLC will try to build transcripts from Exon annotations and requires gene or mRNA in order to perform the mapping and quantitation.

#### 2. Map Reads

- Import sample data and trim/filter on quality and adapter.
- Run RNA-Seq to map and quantify.

> Transcriptomics Analysis -> RNA-Seq Analysis -> RNA-Seq Analysis
* reference with annotations
* Maximum number of hits: 10


## Fixing CLC Genomic RNA-Seq mappings

CLC exports bam files with the reads aligned to Gene's instead of Genomes when using RNA-Seq and annotated reference. To fix the bam file alignments for display on the genome chromosomes you will need the Bam file and:

1. A file with gene name, start pos, end pos, chromosome name, and strand.

```bash
thor assembly:dump_gene_coords -a $ASM_ID -o gene_loc.txt
```

2. A fasta file of the chromosome sequence. Grab from initial source or download from the site at Sequence -> Search Indexed with:

```bash
samtools faidx
```

### Steps

1. Index the Chromosome sequence with samtools

```bash
samtools faidx chrom_file.fa
```

2. Run the gene2chr script

```bash
 LIBS="$(ls ./ | grep ".bam" | awk '{gsub(".bam","");print $0}' | xargs)"
 for x in $LIBS; do echo $x; ruby ../../../tasks/gene2chr.rb $x.bam gene_loc.txt /opt/samtools/samtools-0.1.18/samtools bioentries.fasta $x.fixed; done
```

