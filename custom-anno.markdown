# Custom Annotation

Several tasks are available to add customized annotations from csv or tab delimited files. After adding new annotations don't forget to re-index the features

        thor assembly:reindex

## Annotate by ID
Adds new functional annotations to features using a single existing annotation. For example, mRNA with an existing 'name' annotation can have a 'product' added from a text file containing: 'name1', 'product1' etc..

First find the assembly id

        thor assembly:list

Then run thor annotation:load

        Options:
          -i, [--id-column=N]                  
                                               # Default: 1
          -c, [--anno-column=N]                
                                               # Default: 2
              [--no-index]                     
          -n, --name=NAME                      # Name of new or existing annotation
          -o, --ontology=ONTOLOGY              # Name or Id of ontology for new terms
          -a, --assembly=ASSEMBLY              # Id of Assembly to annotate
          -h, [--header=HEADER]                # Supply flag if a header is present
          -q, [--qualifier=QUALIFIER]          # Name of qualifier to use for lookup
                                               # Default: locus_tag
          -f, [--feature-type=FEATURE_TYPE]    # Only annotate given type if supplied
          -t, [--test=TEST]                    # Supply to perform test only run with no data changes
          -v, [--verbose=VERBOSE]              # Flag for verbose output
          -r, [--remove-splice=REMOVE_SPLICE]  # Remove splice variant (transcript). Id becomes everything prior to first '.'

For example:

        thor annotation:load myProduct.txt -i 1 -c 2 -n 'Product' -o 'Annotation Tags' -a $ASSEMBLY_ID -h -1 'NAME' -f 'mRNA'
 
## Annotate by blast hit ID
Adds new functional annotations to features using the best hit ID from loaded blast reports. For example, a DeNovo assembly with a TAIR10 blast report can be annotated using a text file with TAIR10 ID's.

First get the BlastRun id for the blast dataset you would like to use.

        thor blast:list_run

Then use thor annotation:tag_blast

        Options:
         -a, --new-annotation=NEW_ANNOTATION  
         -i, [--id-column=N]                  
                                       # Default: 1
         -c, [--anno-column=N]                
                                       # Default: 2
             [--no-index]                     
         -h, [--header=HEADER]                # Supply flag if a header is present
         -f, [--feature-type=FEATURE_TYPE]    # If supplied will only annotate given type
         -b, --blast-run=BLAST_RUN            # Id of blast run for lookup
         -o, --ontology=ONTOLOGY              # Name or Id of ontology for new terms
         -t, [--test=TEST]                    # Supply to perform test only run with no data changes
         -v, [--verbose=VERBOSE]              # Supply for verbose output
         -s, [--use-search=USE_SEARCH]        # Use indexed searching for faster lookup

For example:

        thor annotation:tag_blast TAIR_file.csv -a 'Pathway' -o 'LabName' -h -i 1 -c 2 -b $BLAST_RUN_ID

Fix the Tair defs to remove unwanted parts

        thor blast:fix_tair -a $ASM_ID -b $BLAST_RUN_ID