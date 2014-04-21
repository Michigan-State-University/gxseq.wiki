### Login
Save the cookie for subsequent requests.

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
You must include your cookie to be authenticated.
POST /samples.json

