Welcome to the phaidra-ld wiki!

Main resources:
* [Samvera MODS to RDF Working Group: MODS to RDF Mapping Recommendations](https://docs.google.com/document/d/1ffCyIirUkESLefBehafbacsLb_Rq7KJbTxxeoQCyLpw)

### Title

```json
"dce.title": [
    {
      "@type": "bf:Title",
      "bf:mainTitle": {
        "@value": "This is the main title",
        "@language": "deu"
      },
      "bf:subtitle": {
        "@value": "This is subtitle",
        "@language": "deu"
      }
    }
]
```

### Description

```json
"bf:note": [
    {
      "@type": "bf:Note",
      "rdfs:label": {
        "@value": "This is description",
        "@language": "deu"
      }
    }
]
```
### Specific description

```json
"bf:note": [
    {
      "@type": "bf:Note",
      "rdfs:label": {
         "@value": "From the collection of Dr. X. Y. [blue, round]"
      },
      "bf:noteType": "stamp"
    }
]
```

### Role

Personal
```json
"relators:aut": [
    {
      "@type": "schema:Person",
      "schema:givenName": {
        "@value": "Brenda"
      },
      "schema:familyName": {
        "@value": "Walsh"
      },
      "schema:affiliation": {
        "@type": "schema:Organization",
        "schema:name": {
          "@value": "University of Vienna"
        }
      }
    }
  ]
```

Corporate
```json
"relators:aut": [
    {
      "@type": "schema:Organization",
      "schema:name": {
        "@value": "University of Vienna"
      }
    }
]
```

With ID
```json
"relators:aut": [
    {
      "@type": "schema:Person",
      "schema:givenName": {
        "@value": "Brenda"
      },
      "schema:familyName": {
        "@value": "Walsh"
      },
      "skos:exactMatch": "http://id.loc.gov/rwo/agents/n50007142"
    }
  ]
```

### License

```json
"edm:rights": [
  "https://creativecommons.org/licenses/by-nc-nd/4.0/"
]
```

### Type of resource

see also [COAR Resource Type Vocabulary](http://vocabularies.coar-repositories.org/documentation/resource_types/)

```json
"dcterms:type": [
  "http://purl.org/coar/resource_type/c_ecc8"
]
```

### Subject / Classification

Subject
```json
"dcterms:subject": [
  {
   "@type":"skos:Concept",
   "skos:prefLabel": [
     {
       "@value": "crows",
       "@language": "eng"
     },
     {
       "@value": "krähen",
       "@language": "deu"
     }
   ],
   "rdfs:label": [
     {
       "@value": "crows--corvids--birds--animals",
       "@language": "eng"
     },
     {
       "@value": "krähen--rabenvögel--vögel--tiere",
       "@language": "eng"
     }
   ],
   "skos:exactMatch": "https://gd.eppo.int/taxon/1CORVG"
  },
  {
   "@type":"mynamespace:MyAnimals",
   "skos:prefLabel": {
     "@value": "My Unicorn",
     "@language": "eng"
   }
  }
]
```
Temporal
```json
"schema:temporalCoverage": [
  {
    "@value": "1880/1889"
  }
]
```
### Funding

Project
```json
"frapo:isOutputOf": [
  {
   "@type":"foaf:Project",
   "rdfs:label": [
     {
       "@value": "Vom Vorbild zum Abbild",
       "@language": "deu"
     }
   ],
   "skos:exactMatch": "P25958"
  }
]
```

Funder
```json
"frapo:hasFundingAgency": [
  {
   "@type":"frapo:FundingAgency",
   "rdfs:label": [
     {
       "@value": "Austrian Science Fund",
       "@language": "eng"
     }
   ],
   "skos:exactMatch": "http://dx.doi.org/10.13039/501100002428"
  }
]
```

### Analogue image data

see [VRA Core](http://www.core.vraweb.org/)
* [imageOf example](http://core.vraweb.org/examples/html/example029_full.html)
* [TTL example](https://github.com/mixterj/VRA-RDF-Project/blob/master/data/sample/ttl/record2.ttl)


```json
"opaque:digitalOrigin": [
  {
    "@value": "reformatted digital"
  }
],
"vra:imageOf": [
  {
    "@type": "vra:Work",
    "vra:hasTechnique": "http://vocab.getty.edu/aat/300162056",
    "vra:height": {
      "@type": "vra:QuantitativeValue",
      "vra:unitCode": "CMT",
      "vra:value": "10"
    },
    "vra:width": {
      "@type": "vra:QuantitativeValue",
      "vra:unitCode": "CMT",
      "vra:value": "13"
    },
    "vra:hasInscription": {
      "@type": "vra:Inscription",
      "vra:text": {
        "@value": "Whatever is written on the photography"
      }
    }
  }
]

```

### Georeferencing

```json
"dcterms:spatial": {
  "@type": "schema:Place",
  "skos:exactMatch": [
    "http://vocab.getty.edu/tgn/7003182"
  ],
  "skos:prefLabel": [
    {
       "@value": "Gloggnitz"
    } 
  ],
  "rdfs:label": [
    {
       "@value": "Gloggnitz--Niederösterreich--Österreich--Europe--World"
    } 
  ],
  "schema:geo": [
    {
      "@type": "schema:GeoCoordinates",
      "schema:latitude": "47.6833",
      "schema:longitude": "15.95"
    }
  ]
  
}
```

### Language

```json
"dcterms:language": [
  "http://id.loc.gov/vocabulary/iso639-2/deu"
]
```


## JSON-LD context example

```json
{
  "@context": {
    "bf": "http://id.loc.gov/ontologies/bibframe/",
    "dce": "http://purl.org/dc/elements/1.1/",
    "rdfs": "https://www.w3.org/TR/rdf-schema/",
    "dcterms": "http://purl.org/dc/terms/",
    "skos": "http://www.w3.org/2004/02/skos/core#",
    "role": "https://phaidra.org/vocabulary/roles",
    "edm": "http://www.europeana.eu/schemas/edm/",
    "schema": "http://schema.org/",
    "vra": "http://purl.org/vra/",
    "frapo": "http://purl.org/cerif/frapo/"
  }
}
```

#### Namespaces:	

| Vocabulary Name        | Abbreviation           | Vocabulary URL  |
| ------------- | ------------- | ----- |
| BIBFRAME (v.2) | bf |	http://id.loc.gov/ontologies/bibframe/ |
| The Bibliographic Ontology | bibo | http://purl.org/ontology/bibo/ |
| Bibliotek-o | bib |	https://bibliotek-o.org/ |
| Classification Schemes | classSchemes | http://id.loc.gov/vocabulary/classSchemes |
| DBPedia Ontology | dbo | http://dbpedia.org/ontology/  |
| Dublin Core Metadata Element Set, Version 1.1 | dce |	http://purl.org/dc/elements/1.1/ |
| DCMI Metadata Terms | dcterms | http://purl.org/dc/terms/ |
| DCMI Type Vocabulary | dcmitype | http://dublincore.org/documents/2000/07/11/dcmi-type-vocabulary/# |
| EBUCore | ebucore | https://www.ebu.ch/metadata/ontologies/ebucore/ebucore# |
| Europeana Data Model | edm | http://www.europeana.eu/schemas/edm/ |
| FOAF (Friend of a Friend) | foaf | http://xmlns.com/foaf/spec/# |
| OpaqueNamespace  | opaque | http://opaquenamespace.org/ [might change]  |
| Portland Common Data Model | pcdm |	http://pcdm.org/models# |
| RDA Unconstrained | rdau | http://rdaregistry.info/Elements/u/# |
| The RDF Concepts Vocabulary (RDF) | rdf | http://www.w3.org/1999/02/22-rdf-syntax-ns# |
| RDF Schema 1.1 | rdfs | https://www.w3.org/TR/rdf-schema/ |
| MARC Code List for Relators | relators | http://id.loc.gov/vocabulary/relators |
| Schema.org | schema |	http://schema.org/ |
| SKOS Simple Knowledge Organization System | skos | http://www.w3.org/2004/02/skos/core# |
| SKOS Simple Knowledge Organization System eXtension for Labels | skosxl | http://www.w3.org/2008/05/skos-xl |
| Standard Identifiers Scheme | identifiers | http://id.loc.gov/vocabulary/identifiers |
| The Funding, Research Administration and Projects Ontology | frapo | http://purl.org/cerif/frapo |

#### Other resources:
* https://www.loc.gov/bibframe/docs/pdf/bf2-titles-march2017.pdf
