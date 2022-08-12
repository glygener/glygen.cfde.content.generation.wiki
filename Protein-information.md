## Rendering

### Template for protein information
```
## Protein Details

**UniProtKB Accession**: [{UNIPROT_AC}]({LINK_OUT_URL})  
**RefSeq ID**: {REFSEQ_ID}  
**RefSeq Name**: {REFSEQ_NAME}   
**Gene Name**: {GENE_NAME}  
**Gene Location**: {GENE_LOCATION}
**Ensembl Gene ID**: {ENSEMBL_ID}  
**Disease**: {DISEASE_NAME} ({DO_ID})
**Glycosylation Summary**: {GLYCOSYLATION}

More information for protein [{UNIPROT_AC}]({LINK_OUT_URL}) is available on GlyGen
```

**Please note**:  
* All lines except headline, UniProtKB Accession are optional. If no value is provided in JSON or the API the entire line will not be shown.
* Disease is a list of entries that should be shown comma separated. 