Welcome to the phaidra-ld wiki!

Main resources:
* [Samvera MODS to RDF Working Group: MODS to RDF Mapping Recommendations](https://docs.google.com/document/d/1ffCyIirUkESLefBehafbacsLb_Rq7KJbTxxeoQCyLpw)

### Title (vs Subtitle)

The Samvera mapping just merges subtitle into title, but I think it won't hurt to keep it separately as well.

Minted
```ttl
<https://example.org/objects/1> dce:title <https://example.org/titles/1> .

<https://example.org/titles/1> a bf:Title ;
                               rdfs:label "The wintermind : William Bonk and American letters" ;
                               bf:mainTitle  "The wintermind" ;
                               bf:subtitle "William Bonk and American letters" .
```

Direct
```ttl
<https://example.org/objects/1> dcterms:title "The wintermind : William Bonk and American letters" .
```

### Description

Minted
```ttl
<https://example.org/objects/1> bf:note <https://example.org/notes/1> .
<https://example.org/objects/1> bf:note <https://example.org/notes/2> .
 
<https://example.org/notes/1> a bf:Note ;  
                              rdfs:label "Lorem Ipsum Bacon" .
<https://example.org/notes/2> a bf:Note ;
                              bf:noteType "signature" ;  
                              rdfs:label "XA-1284" .

```

Direct
```ttl
<https://example.org/objects/1> skos:note "XA-1284" .
<https://example.org/objects/1> skos:note "Lorem Ipsum Bacon" .
```

### Role

Minted
```ttl
<https://example.org/objects/1> relators:art <http://example.org/names/1> ;
				relators:ltg <http://example.org/names/1> .
<http://example.org/names/1> a foaf:Person ;
				     foaf:firstName "George" ;
                                     foaf:surname "Bellows";
				     skos:exactMatch <http://id.loc.gov/rwo/agents/n50007142> 
```

Direct
```ttl
<https://example.org/objects/1> relators:pht "Walsh, Brenda" .
```

### License

```ttl
<https://example.org/objects/1> edm:rights <https://creativecommons.org/licenses/by-nc-nd/4.0/> .
```


### Type of resource

see also [COAR Resource Type Vocabulary](http://vocabularies.coar-repositories.org/documentation/resource_types/)

```ttl
<https://example.org/objects/1> dcterms:type <http://purl.org/coar/resource_type/c_ddb1>
```

## JSON-LD example

```json
{
  "@context": {
    "bf": "http://id.loc.gov/ontologies/bibframe/",
    "dce": "http://purl.org/dc/elements/1.1/",
    "rdfs": "https://www.w3.org/TR/rdf-schema/",
    "dcterms": "http://purl.org/dc/terms/",
    "skos": "http://www.w3.org/2004/02/skos/core#",
    "relators": "http://id.loc.gov/vocabulary/relators",
    "foaf": "http://xmlns.com/foaf/spec/#",
    "edm": "http://www.europeana.eu/schemas/edm/"
  },
  "dce.title": [
    {
      "@type": "bf:Title",
      "rdfs:label": "Blabla : Subla",
      "@language": "deu",
      "bf:mainTitle": "Blabla",
      "bf:subtitle": "Subla"
    }
  ],
  "bf:note": [
    {
      "@type": "bf:Note",
      "@language": "deu",
      "rdfs:label": "Lorem Impsum"
    },
    {
      "@type": "bf:Note",
      "rdfs:label": "XA-1234",
      "bf:noteType": "signature"
    }
  ],
  "relators:aut": [
    {
      "@type": "foaf:Person",
      "foaf:firstName": "Brenda",
      "foaf:surname": "Walsh"
    }
  ],
  "edm:rights": "https://creativecommons.org/licenses/by-nc-nd/4.0/",
  "dcterms:type": "http://purl.org/coar/resource_type/c_ecc8"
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

#### Other resources:
* https://www.loc.gov/bibframe/docs/pdf/bf2-titles-march2017.pdf
