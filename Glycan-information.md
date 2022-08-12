## Rendering


### Templates for Glycan information
The following template is used for rendering the glycan information. Words in `{}` indicate placeholders that need to be substituted by data values from the `compound.data.json` file or the GlyGen API.

```
## Glycan Details

![Image]({IMAGE_URL})

**GlyTouCan Accession**: [{GLYTOUCAN_ID}]({LINK_OUT_URL})  
**PubChem CID**: {PUBCHEM_CID}  
**Monoisotopic Mass**: {MASS} Da  
**Composition**: {COMPOSITION}  
**Motifs**: [{MOTIF_NAME}]({MOTIF_URL})
**Organism**: {SPECIES_NAME}  

More information for glycan [{GLYTOUCAN_ID}]({LINK_OUT_URL}) is available on GlyGen
```
**Please note**:
* All lines except headline, image and GlyTouCan Accession are optional. If no value is provided in JSON or the API the entire line will not be shown.
* EXCEPT for PubChem CID. If no CID is present it will say `**PubChem CID**: No CID available  `.
* Mass should be formated in American style (`,##0.00`)
* Motifs and Organism are lists of values. They should be comma separated.  

### Example 1 - complete information
**Glycan Details**

![Image](https://api.glygen.org/glycan/image/G17689DH)

**GlyTouCan Accession**: [G17689DH](https://www.glygen.org/glycan/G17689DH)  
**PubChem CID**: 25098607  
**Monoisotopic Mass**: 2,368.84 Da  
**Composition**: Hex5 HexNAc4 dHex1 NeuAc2  
**Motifs**: [Type 2 LN](https://www.glygen.org/motif/GGM.000001), [3-Sialyl-LN (type 2)](https://www.glygen.org/motif/GGM.000034)  
**Organism**: Homo sapiens, Mus musculus, Rattus norvegicus  

More information for glycan [G17689DH](https://www.glygen.org/glycan/G17689DH) is available on GlyGen

### Example 2 - minimum information
**Glycan Details**

![Image](https://api.glygen.org/glycan/image/G53621MK)

**GlyTouCan Accession**: [G53621MK](https://www.glygen.org/glycan/G53621MK)  
**PubChem CID**: No CID available  
**Organism**: Homo sapiens  

More information for glycan [G53621MK](https://www.glygen.org/glycan/G53621MK) is available on GlyGen

## Extracting information directly from GlyGen API
The following sections will explain how to extract the necessary information from the GlyGen API rather than the `compound.data.json`. The URL for the API calls follows this pattern:  
`https://api.glygen.org/glycan/detail/{GLYTOUCAN_ID}`

The GlyTouCan ID is the only required parameter. The response is a JSON file with the glycan details information, needed to generated the data to fill the template above.

### IMAGE_URL
The image URL is not in the JSON file but can be build following the pattern:  
`https://api.glygen.org/glycan/image/{GLYTOUCAN_ID}`

### LINK_OUT_URL
The link out URL is not in the JSON file but can be build following the pattern:
`https://www.glygen.org/glycan/{GLYTOUCAN_ID}`

### PUBCHEM_CID
```
  "crossref": [
    {
      "url": "https://pubchem.ncbi.nlm.nih.gov/compound/25098607", 
      "id": "25098607", 
      "database": "PubChem Compound"
    },
    ... 
```
In the `crossref` section look for an object with the `"database": "PubChem Compound"`. The `id` property of this object provides the PubChem CID.

### MASS
```
  "mass": 2368.84, 
```
The mass property contains the mono-isotopic mass. Ensure that numbers are formatted correctly. 

### COMPOSITION
```
  "composition": [
    {
      "residue": "dhex", 
      "count": 1, 
      "url": "https://pubchem.ncbi.nlm.nih.gov/compound/840", 
      "name": "6-Deoxy-Hexose", 
      "cid": "840"
    }, 
```
The `composition` property contains a list of composition component objects. From each objects the `residue` and `count` property are required to build the COMPOSITION string. First all components need to be ordered by `residue` in the following order:
* hex
* hexnac
* hexn
* dhex
* neuac
* neugc
* hexa
* pent
* p
* s
* other

Each residue needs to be translated to its print name:
* hex => Hex
* hexnac => HexNAc
* hexn => HexN
* dhex => dHex
* neuac => NeuAc
* neugc => NeuGc
* hexa => HexA
* pent => Pen
* p => P
* s => S
* other => Other

Then for each component with a `count` > 0 it will be rendered using `print name` directly followed by `count`. The individual components are separated by a whitespace.  

### MOTIF_NAME and MOTIF_URL
```
  "motifs": [
    {
      "keywords": "LacNAc; N-acetyllactosamine; N-acetyllactosamine type 2", 
      "synonym": "N-acetyllactosamine", 
      "id": "GGM.000001", 
      "name": "Type 2 LN"
    }, 
```
The `motifs` property contains a list of objects each describing one motif associated with the glycan. The `name` property of the object contains the motif name used for MOTIF_NAME. MOTIF_URL is build by using the `id` property and appending it to the URL `https://www.glygen.org/motif/`.

### SPECIES_NAME
```
 "species": [
    {
      "common_name": "Human", 
      "annotation_category": "Direct", 
      "evidence": [
        {
          "url": "https://glyconnect.expasy.org/browser/structures/1077", 
          "id": "1077", 
          "database": "GlyConnect"
        }, 
        ...
      ], 
      "taxid": 9606, 
      "name": "Homo sapiens"
    },
    ... 
```
The `species` property contains a list of objects describing the species information. The `name` property of the object contains the species name. Please note that `taxid` property contains the NCBI Taxonomy property of the species and could be used to make the species name a link to a webpage using this ID. CDFE species pages would not work since they do not use NCBI Taxonomy ID as part of their URLs.