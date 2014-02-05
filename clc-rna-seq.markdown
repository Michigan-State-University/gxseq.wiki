# CLC RNA-Seq Pipeline
This guide shows an example pipeline to analyze RNA-Seq samples using the CLC-Genomics Workbench. The end results can be loaded directly into the Genome Suite for further investigation.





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

