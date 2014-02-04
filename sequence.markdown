# Adding Assemblies ( Genomes and Transcriptomes )

## Before Loading Sequence

```bash
#Load the ncbi taxonomy tree if it has not beed done yet.
thor taxonomy:load

#Find the taxon Id for your sequence.
thor taxonomy:find "Escherichia coli" --rank 'species'
	
	-	-	TaxonID	Rank	Name	Name Class
		0)	444	species	Escherichia coli	scientific name

# Try to find a strain also
thor taxonomy:find "MG1655"
	
	-	-	TaxonID	Rank	Name	Name Class
		0)	442828	no rank	Escherichia coli MG1655	synonym
		1)	442828	no rank	Escherichia coli str. K-12 substr. MG1655	scientific name
```

## Loading a Genome
It is pretty simple to load a genome from a Genbank file.

        thor sequence:load my_genome.gbk --verbose


To control the version and species information use --species_id, --strain_id and --version
For a list of additional options run

        thor sequence:help load

## Loading a Transcriptome

Transcriptomes generally need more user input. Here are the command line in parts.

The --transcriptome flag is used to distinguish between Genome and Transcriptome in the listing 
A Transcriptome is probably in Fasta format so it would start something like this

        thor sequence:load transcriptome_sequence_file.fa --transcriptome

Now add the species and/or strain information. A Genbank file should define this but Fasta will not.
If no strain_id is available thats okay, it will default to the species_id.

        --species_id 444 --strain_id 442828
		
For expression data you need a feature for every sequence, say an mRNA or Gene. A Genbank might have these already but Fasta will not
	
        --add_entry_feature "mRNA"

Fasta does not define the division or molecule type either. The load will fail with several options displayed to choose from. You might use "HTC - unfinished high-throughput cDNA sequencing" and "mRNA - A cDNA sequence derived from mRNA"

        --division "HTC" --molecule_type "mRNA"
	
You might want to clean up the contig names from your assembly. Supply a prefix to renumber_contigs and they will be numbered sequentially. This outputs your prefix + 6 digit renumber .i.e   Prefix000001, Prefix999001

	--renumber-contigs M01

The default source for all annotaitons is "EMBL/GenBank/SwissProt". If your sequence is from a custom assembly or different database give it a custom source. Source names are displayed in the app and used to distinguish annotation sets

        --source_name "LabName"

The verbose output might be too much information for a transcriptome. You can supply show_percent to get a simple progress meter instead

        --show_percent

If you are adding a new Version of an existing species/strain you need to make sure it has a unique version

        --version "TAIR10"

Final Transcriptome Load line for a custom E. Coli MG1655 assembly

        thor sequence:load sequence_file.fa --transcriptome --species_id 444 --strain_id 442828 --add_entry_feature "mRNA" --division "HTC"  --molecule_type "mRNA" --renumber-contigs "M01" --source 'LabName' --show_percent
