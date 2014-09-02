### Login
Save the cookie for subsequent requests. You must include your cookie to be authenticated.

POST /users/sign_in

```json
{
 "user": {
   "login" : "user",
   "password" : "pass"
}}
```

### Assemblies
GET /assemblies.json

```json
 {
  "assemblies": [{
    "id": 10340,
    "type": "Transcriptome",
    "species_id": 161049,
    "species": "Plantago ovata",
    "taxon_id": 161049,
    "taxon": "Plantago ovata",
    "version": "CLC1"
  }, {
    "id": 10200,
    "type": "Genome",
    "species_id": 10439,
    "species": "Escherichia coli",
    "taxon_id": 451495,
    "taxon": "Escherichia coli str. K-12 substr. MG1655",
    "version": "1"
  }]
}
```

### Samples
POST /samples.json

Valid Sample Types: ChipChip, ChipSeq, ReSeq, RnaSeq, Variant

Valid Asset Types: Bam, BigWig, ForwardBigWig, ReverseBigWig, TabixVcf, Vcf, Wig

```json
{
  "sample" : {
    "type": "RnaSeq",
    "assembly_id": 10200,
    "group_id": 10100,
    "name": "Sample123",
    "description": "Interesting descriptive paragraph",
    "traits_attributes": [
      {"key": "Trait1", "value": "asdf"},
      {"key": "Trait2", "value": "asdf"},
    ],
    "assets_attributes": [
      {"type": "Bam", "local_path": "/path/to/data"},
      {"type": "BigWig", "local_path": "/path/to/data"}
    ]
  }
}

```
POST /samples/:id/add_counts.json

Valid Sample Types:
Valid Asset Types:

```json
{
  "count_table" : {
    "local_path": "/path/to/data",
    "feature": "Gene",
    "key": "locus_tag",
    "options": {
      "i": 1,
      "n": 2,
      "c": 3,
      "q": 4,
      "h": true,
      "s": false
    }
  }
}
```
