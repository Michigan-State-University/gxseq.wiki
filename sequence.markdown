# Adding Assemblies ( Genomes and Transcriptomes )

## Before Loading Sequence

Load the ncbi taxonomy tree if it has not beed done yet.

```bash
thor taxonomy:load
```

Find the taxon Id for your sequence.
```bash
thor taxonomy:find "Escherichia coli" --rank 'species'
	
	-	-	TaxonID	Rank	Name	Name Class
		0)	444	species	Escherichia coli	scientific name
```

Try to find a strain also
```bash
	thor taxonomy:find "MG1655"
	
	-	-	TaxonID	Rank	Name	Name Class
		0)	442828	no rank	Escherichia coli MG1655	synonym
		1)	442828	no rank	Escherichia coli str. K-12 substr. MG1655	scientific name
```