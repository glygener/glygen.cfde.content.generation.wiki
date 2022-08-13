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

### Example 1 - complete information
**Protein Details**

**UniProtKB Accession**: [P14210](https://www.glygen.org/protein/P14210)  
**RefSeq ID**: NP_000592  
**RefSeq Name**: hepatocyte growth factor isoform 1 preproprotein  
**Gene Name**: HGF  
**Gene Location**: Chromosome: 7(81,770,438 - 81,699,008)  
**Ensembl Gene ID**: ENSG00000019991  
**Disease**: autosomal recessive nonsyndromic deafness 39(DOID:0110497)  
**Glycosylation Summary**: 5 site(s) total, 55 N-linked annotation(s) at 4 site(s), 3 O-linked annotation(s) at 1 site(s)  

More information for protein [P14210](https://www.glygen.org/protein/P14210) is available on GlyGen

### Example 2 - minimum information
**Protein Details**

**UniProtKB Accession**: [P0DTC2](https://www.glygen.org/protein/P0DTC2)  
**Glycosylation Summary**: No glycosylation reported

More information for protein [P0DTC2](https://www.glygen.org/protein/P0DTC2) is available on GlyGen