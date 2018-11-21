:exclamation: :exclamation: :exclamation: This specification is a draft :exclamation: :exclamation: :exclamation: 

[Introduction](#introduction)
* [Digital object metadata](#digital-object-metadata)  
* [Analog object metadata](#analog-object-metadata)  
* [Subject metadata](#subject-metadata)  

[Metadata fields](#metadata-fields)
* [General](#general) 
  * [Type of resource](#type-of-resource)  
  * [Membership](#membership)  

* [Bibliographic](#bibliographic) 
  * [Title](#title)
  * [Language](#language)  
  * [Roles](#roles)
  * [Publisher](#publisher)  
  * [Awards](#awards)  

* [Bibliographic relations](#bibliographic-relations)
  * [Contained In](#contained-in)
  * [Adaptation Of](#adaptation-of)

* [Content](#content)  
  * [Description](#description-1)  
  * [Classification](#classification)
  * [Ad hoc classification](#ad-hoc-classification)
  * [Subject](#subject)
  * [Keywords](#keywords)
  * [Genre](#genre)
  * [Temporal coverage](#temporal-coverage)
  * [Supplementary material](#supplementary-material)

* [Rights](#rights) 
  * [License](#license)
  * [Rights statement](#rights-statement)

* [Funding](#funding)
  * [Funder](#funder)
  * [Project](#project)

* [Physical object](#physical-object)
  * [Accession number](#accession-number)
  * [Call number / Shelf mark](#call-number--shelf-mark)
  * [Physical location](#physical-location)
  * [Inscription](#inscription)
  * [Material](#material)
  * [Technique](#technique)  
  * [Width](#width)
  * [Height](#height)
  * [Depth](#depth)
  * [Weight](#weight)

* [Provenance](#provenance)  

* [Georeference](#georeference)  

* [Technical](#technical)  
  * [Available language](#available-language)
  * [Subtitle language](#subtitle-language)
  * [Sound characteristic](#sound-characteristic)
  * [Duration](#duration)
  * [File name](#file-name)
  * [MIME type](#mime-type)

[Namespaces](#namespaces) 

[Resources](#resources) 

# Introduction

See [Phaidra Metadata](https://github.com/phaidra/phaidra-ld/wiki/Phaidra-Metadata) wiki page for a brief introduction to the concept of "digital object", "analog object" and "subject" metadata.

## Digital object metadata

Digital object metadata can contain all metadata fields where 'digital' has a  :heavy_check_mark:

```json
"role:dtc": [
  {
    "@type": "schema:Organization",
    "schema:name": {
      "@value": "Digital Archive of This and That"
    }
  }
],
"role:uploader": [
  {
    "@type": "schema:Person",
    "schema:givenName": {
      "@value": "Rasta"
    },
    "schema:familyName": {
      "@value": "Blasta"
    }
  }
],
"edm:rights": "https://creativecommons.org/licenses/by-nc-nd/4.0/",
"dcterms:subject": [ 
  {
   "@type":"skos:Concept",
   "skos:prefLabel": [
     {
       "@value": "krähen",
       "@language": "deu"
     }
   ],
   "skos:exactMatch": "https://gd.eppo.int/taxon/1CORVG"
  },
  {
    "@type":"phaidra:Subject",
    ... see Subject metadata ...
  }
],
"prov:wasDerivedFrom": {
  "@type":"phaidra:DigitizedObject",
  ... see Analog object metadata ...
}
```

## Analog object metadata

Analog object metadata can contain all metadata fields where 'analog' has a  :heavy_check_mark:

Analog object metadata metadata are distinguished from a usual subject by using the type phaidra:DigitizedObject.

```json
"dcterms:subject": {
  "@type":"phaidra:DigitizedObject",
  "dce:title": [
    {
      "@type": "bf:Title",
      "bf:mainTitle": {
        "@value": "Violine und Klavier",
        "@language": "deu"
      }
    }
  ],
  "bf:note": [
    {
      "@type": "bf:Note",
      "rdfs:label": {
        "@value": "Weihnachtskonzert von Erika und Max",
        "@language": "deu"
      }
    }
  ],
  "role:cmp": [
    {
      "@type": "schema:Person",
      "schema:givenName": {
        "@value": "Max"
      },
      "schema:familyName": {
        "@value": "Mustermann"
      }
    }
  ],
  "role:itr": [
    {
      "@type": "schema:Person",
      "schema:givenName": {
        "@value": "Erika"
      },
      "schema:familyName": {
        "@value": "Mustermann"
      }
    }
  ],
  "bf:provisionActivity": [
    {
      "@type": "bf:Publication",
      "bf:agent": {
        "@type": "schema:Organization",
        "schema:name": {
          "@value": "Example Publishing"
        }
      },
      "bf:place": {
        "@type": "schema:Place",
        "skos:exactMatch": [
          "http://vocab.getty.edu/page/tgn/7003097"
        ],
        "skos:prefLabel": [
          {
            "@value": "Graz"
          } 
        ]
      },
      "bf:date": "1996"
    }
  ],
  "bf:shelfMark": [ "CD5009" ],
  "opaque:cco_accessionNumber": [ "XA 11/96" ],
  "schema:duration": "PT44M5S"
}
```

## Subject metadata

Subject metadata can contain all metadata fields where 'subject' has a  :heavy_check_mark:

Subject metadata are distinguished from a usual subject by using the type phaidra:Subject.

```json
"dcterms:subject": [
  {
   "@type":"phaidra:Subject",
   "skos:prefLabel": {
     "@value": "Painting of St. Nicholas",
     "@language": "eng"
   },
   "role:art": [
    {
      "@type": "schema:Person",
      "schema:name": {
        "@value": "Anonymous"
      },
    }
   ],
   "schema:temporalCoverage": [
      {
        "@value": "11th century"
      }
    ]
  }
]
```

```json
"dcterms:subject": [
  {
   "@type":"phaidra:Subject",
   "skos:prefLabel": {
     "@value": "External resources",
     "@language": "eng"
   },
   "schema:url": [
     "https://wikipedia.org/wiki/Saint_Nicholas",
     "https://www.heiligenlexikon.de/BiographienN/Nikolaus_von_Myra.htm"
   ]
  }
]
```

# Metadata fields

## General




### Type of resource

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :x: | :x: |

#### Description

The Resource Type vocabulary defines concepts to identify the genre of a resource. Such resources, like publications, research data, audio and video objects, are typically deposited in institutional and thematic repositories or published in ejournals. This vocabulary supports a hierarchical model that relates narrower and broader concepts. Multilingual labels regard regional distinctions in language and term. Concepts of this vocabulary are mapped with terms and concepts of similar vocabularies and dictionaries.

[COAR Resource Type Vocabulary](http://vocabularies.coar-repositories.org/documentation/resource_types/)

#### Form definition examples

```js
{
  predicate: 'dcterms:type',
  metadataset: 'digital',
  component: 'p-select',
  vocabulary: 'http://purl.org/coar/resource_type/',
  required: true,
  multiplicable: false,
  label: 'Resource type',
  value: ''
}
```

#### JSON-LD Example

```json
"dcterms:type": [
  "http://purl.org/coar/resource_type/c_ecc8"
]
```

### Membership

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :x: | :x: |

TODO see mods:relatedItem in samvera mapping

## Bibliographic

### Title 

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | 

#### Description

A name given to the resource. Typically, a Title will be a name by which the resource is formally known.

#### Form definition examples

```js
{
  predicate: 'dce:title',
  metadataset: 'digital',
  component: 'p-title',
  required: true,
  multiplicable: true,
  multilingual: true,
  label: 'Title',
  title: '',
  subtitle: '',
  language: '',
}
```

#### JSON-LD Example

```json
"dce:title": [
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
### Language

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |

#### Form definition examples

```js
{
  predicate: 'dcterms:language',
  metadataset: 'digital',
  component: 'p-select',
  vocabulary: 'lang',
  required: true,
  multiplicable: true,
  label: 'Language',
  value: ''
}
```

#### JSON-LD example

```json
"dcterms:language": [
  "deu"
]
```

### Roles

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |

#### Description

Contributors. The list of possible roles comes from [MARC Code List for Relators](https://www.loc.gov/marc/relators/relaterm.html) with following Phaidra extensions:

```js
'initiator': 'Initiator',
'evaluator': 'Evaluator',
'technicalinspector': 'Technical inspector',
'textprocessor': 'Textprocessor',
'pedagogicexpert': 'Pedagogic expert',
'interpreter': 'Interpreter',
'digitiser': 'Digitiser',
'keeperoftheoriginal': 'Keeper of the original',
'adviser': 'Adviser',
'degreegrantor': 'Degree grantor',
'uploader': 'Uploader'
```

#### Form definition examples

```js
{
  predicate: 'role',
  metadataset: 'digital',
  component: 'p-entity',
  type: 'personal',
  multiplicable: true,
  ordered: true,
  ordergroup: 'general-entity',
  label: 'Contributions',
  firstname: '',
  lastname: '',
  role: '',
  date: ''
}
```

#### JSON-LD example

Personal
```json
"role:aut": [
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
"role:aut": [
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
"role:aut": [
    {
      "@type": "schema:Person",
      "schema:givenName": {
        "@value": "Erika"
      },
      "schema:familyName": {
        "@value": "Mustermann"
      },
      "skos:exactMatch": "http://id.loc.gov/rwo/agents/n50007142"
    }
  ]
```

With date  
:exclamation: dcterms:date is not valid in schema:Person, but I find it practical because the role (eg photographer) often implicitly defines an event (was photographed) and adding a date to it (as it is in uwmetadata) is a simple solution to otherwise rather complex modeling of roles through events. Samvera mapping does not seem to respect the ontologies 100% either, so I guess we can get away with this.
```json
"role:aut": [
    {
      "@type": "schema:Person",
      "schema:givenName": {
        "@value": "Max"
      },
      "schema:familyName": {
        "@value": "Mustermann"
      },
      "dcterms:date": "2018-09-11"
    }
  ]
```

### Publisher

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :x: |

#### Description

TODO

#### Form definition examples

TODO

#### JSON-LD example

```json
"bf:provisionActivity": [
  {
    "@type": "bf:Publication",
    "bf:agent": {
      "@type": "schema:Organization",
      "schema:name": {
        "@value": "Example Publishing"
      }
    },
    "bf:place": {
      "@type": "schema:Place",
      "skos:exactMatch": [
        "http://vocab.getty.edu/page/tgn/7003097"
      ],
      "skos:prefLabel": [
        {
          "@value": "Graz"
        } 
      ]
    },
    "bf:date": "1996"
  }
]
```

### Awards

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |

#### Description

Information on awards associated with the described resource.

:exclamation: Bibframe says this should be literal, but I can see it being exactMatch to some awards vocabulary? So I keep it as skos:Concept.

#### Form definition examples

TODO

#### JSON-LD example

```json
"bf:awards": [
  {
    "@type": "skos:Concept",
    "skos:prefLabel": [
      {
        "@value": "Butaca Awards 2002: Millor actor català de cinema"
      } 
    ]
  },
  {
    "@type": "skos:Concept",
    "skos:prefLabel": [
      {
        "@value": "Karlovy Vary International Film Festival 2002: Special Mention",
        "@language": "eng"
      } 
    ]
  }
]
```

## Bibliographic relations

### Contained In

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :x: |

#### Description

TODO

#### Form definition examples

TODO

:question: Should we not use dce:title->bf:Title for the title of the journal?

#### JSON-LD example

```json
"rdau:containedIn.en": [
  {
   "@type": "schema:CreativeWork",
   "rdfs:label": "Journal of Clinical Investigation",
   "bibo:volume": "1",
   "bibo:issue": "10",
   "identifiers:issn": "0021-9738",
   "dcterms:issued": "2017-05-10"
  }
],
"schema:pageStart": "4387",
"schema:pageEnd": "4394"
```

### Adaptation of

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:  |

#### Description

Relates a work to a work that has been modified for a purpose, use, or medium other than that for which it was originally intended.

#### Form definition examples

TODO

#### JSON-LD example

```json
"rdau:adaptationOf.en": [
 {
  "@type": "schema:CreativeWork",
  "dce:title": [
   {
    "@type": "bf:Title",
    "bf:mainTitle": {
      "@value": "The Third Son",
      "@language": "eng"
    }
   }
  ],
  "role:aut": [
    {
      "@type": "schema:Person",
      "schema:givenName": {
        "@value": "Andrei"
      },
      "schema:familyName": {
        "@value": "Platanov"
      }
    }
  ]
 }
]
```

## Content

### Description

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | 

#### Description

Information, usually in textual form, on attributes of a resource or some aspect of a resource.

#### From definition example

```js
{
  predicate: 'bf:note',
  type: 'bf:Note',
  metadataset: 'digital',
  component: 'p-text-field',
  multiplicable: true,
  multilingual: true,
  multiline: true,
  label: 'Description',
  value: '',
  language: ''
}
```

#### JSON-LD example

```json
"bf:note": [
    {
      "@type": "bf:Note",
      "rdfs:label": {
        "@value": "This is a description",
        "@language": "deu"
      }
    }
]
```

A note may have a type, expressed by class. There are no specific note classes defined within
BIBFRAME, so the class would be from our own [vocabulary](#description-type-vocabulary). 

```json
"bf:note": [
    {
      "@type": "phaidra:ConditionNote",
      "rdfs:label": {
         "@value": "Top-left corner damaged by plasma cannon",
         "@language": "eng"
      }
    }
]
```

#### Description type vocabulary

| Label | Class | Comment |
| ----------------------- | ------------------------ | ----------------- |
| <default> | bf:Note | General description |
| Remark | phaidra:Remark | Additional information |
| Condition | phaidra:ConditionNote | Condition of the analogue object |
| Reproduction note | phaidra:ReproductionNote | States if the analogue object is a copy or an original |
| Digitization note | phaidra:DigitizationNote | Describes the digitization process (eg. scanner, OCR process...) |

### Classification

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |

#### Description

Classifies the object using a controlled vocabulary.

#### Form definition examples

TODO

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
  }
]
```

### Ad hoc classification

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |

#### Description

Classifies the object using an ad-hoc controlled vocabulary, ie using the terms user provides, but treating them as new terms for a local vocabulary

:exclamation: This isn't implemented, it's just a note on how to do such thing if it should be needed

#### Form definition examples

TODO

```json
"dcterms:subject": [
  {
   "@type":"mynamespace:MyAnimals",
   "skos:prefLabel": {
     "@value": "My Unicorn",
     "@language": "eng"
   }
  }
]
```

### Subject

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |

#### Description

Content matter.

#### Form definition examples

TODO

:exclamation: using rdfs:comment to mark to what 'input field' this subject should go to or to be able to index it separately. Not sure it is right, but I need something like that and using custom predicates (like some others do) seems wrong to me.

```json
"dcterms:subject": [
  {
   "@type":"skos:Concept",
   "skos:prefLabel": [
     {
       "@value": "romans",
       "@language": "eng"
     }
   ],
   "rdfs:comment": [
      "ethnographic"
    ]
  }
]
```

### Keywords

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |

#### Description

Keywords

#### Form definition examples

```js
{
  predicate: 'dce:subject',
  metadataset: 'digital',
  component: 'p-text-field-suggest',
  suggester: 'keywordsuggester'
  multiplicable: true,
  multilingual: true,
  label: 'Keyword',
  value: ''
}
```

#### JSON-LD Example

```json
"dce:subject": [
  {
    "@type": "skos:Concept",
    "skos:prefLabel": {
      "@language": "eng",
      "@value": "barbaricum"
    }
  },
  {
    "@type": "skos:Concept",
    "skos:prefLabel": {
      "@language": "eng",
      "@value": "rome"
    }
  }
]
```
### Genre

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |

#### Description

A term or terms that designate a category characterizing a particular style, form, or content, such as artistic, musical, literary composition, etc.

#### Form definition examples

TODO

#### JSON-LD example

```json
"edm:hasType": [
  {
    "@type": "skos:Concept",
    "rdfs:label": {
      "@value": "science-fiction film",
      "@language": "eng"
    },
    "skos:exactMatch": "http://vocab.getty.edu/aat/300375155"
  }
]
```

### Temporal coverage

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :x: | :heavy_check_mark: |

#### Description

The temporalCoverage indicates the period that the content applies to, i.e. that it describes.

#### Form definition examples

```js
{
  predicate: 'schema:temporalCoverage',
  metadataset: 'analog',
  component: 'p-text-field',
  label: 'Temporal coverage',
  value: ''
}
```

#### JSON-LD Example

```json
"schema:temporalCoverage": [
  {
    "@value": "1880/1889"
  }
]
```

### Supplementary material

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :x: | 

#### Description

Material such as an index, bibliography, appendix intended to supplement the primary content of a resource.

#### Form definition examples

```js
TODO
```

#### JSON-LD example

```json
"bf:supplementaryContent": [ 
  {
    "@type": "bf:SupplementaryContent",
    "skos:prefLabel": {
      "@value": "Interaktive Menü",
      "@language": "deu"
    }
  },
  {
    "@type": "bf:SupplementaryContent",
    "skos:prefLabel": {
      "@value": "Szenenauswahl",
      "@language": "deu"
    }
  }
]
```

## Rights

### License

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :x: | :x: |

#### Description

Defines license of the digital object.

#### Form definition examples

```js
{
  predicate: 'edm:rights',
  metadataset: 'digital',
  component: 'p-select',
  vocabulary: 'licenses',
  label: 'License',
  value: ''
}
```

#### JSON-LD example

```json
"edm:rights": "https://creativecommons.org/licenses/by-nc-nd/4.0/"
```

### Rights statement

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :x: | :x: |

#### Description

Additional rights statement.

#### Form definition examples

```js
{
  predicate: 'dce:rights',
  metadataset: 'digital',
  component: 'p-text-field',
  multiline: true,
  multilingual: true,
  label: 'Rights statement',
  value: '',
  language: ''
}
```

#### JSON-LD example

```json
"dce:rights": [
  {
    "@value": "You may find additional information about the copyright status of the Item on the website of the organization that has made the Item available.",
    "@language": "eng"
  }
]
```



## Funding

### Funder

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | 

#### Description

Describes the funding agency associated with the resource.

#### Form definition examples

```js
{
  predicate: 'frapo:hasFundingAgency',
  metadataset: 'digital',
  component: 'p-funder',
  multiplicable: true,
  name: '',
  nameLanguage: '',
  identifier: ''
}
```

#### JSON-LD example

```json
"frapo:hasFundingAgency": [
  {
   "@type":"frapo:FundingAgency",
   "rdfs:label": {
     "@value": "Austrian Science Fund",
     "@language": "eng"
   },
   "skos:exactMatch": "http://dx.doi.org/10.13039/501100002428"
  }
]
```

### Project

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | 

#### Description

Describes the project that is associated with the resource.

#### Form definition examples

```js
{
  predicate: 'frapo:isOutputOf',
  metadataset: 'digital',
  component: 'p-project',
  multiplicable: true,
  name: '',
  nameLanguage: '',
  description: '',
  descriptionLanguage: '',
  identifier: '',
  homepage: ''
}
```

#### JSON-LD example


```json
"frapo:isOutputOf": [
  {
   "@type":"foaf:Project",
   "rdfs:label": {
     "@value": "Vom Vorbild zum Abbild",
     "@language": "deu"
   },
   "rdfs:comment": {
     "@value": "From Object to Icon is an interdisciplinary research project, conducted at the Institute of Egyptology in cooperation with the research group Multimedia Information Systems at the University of Vienna. It is based on the research that was initiated with the project MeKeTRE.",
     "@language": "eng"
   },
   "foaf:homepage": "http://meketre.org/",
   "skos:exactMatch": "P25958"
  }
]
```

## Physical object

### Accession number

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :x: | :heavy_check_mark: | :heavy_check_mark: | 

#### Description

Use for identification number assigned to a particular donation or acquisition of the analogue object.

#### Form definition examples

```js
{
  predicate: 'opaque:cco_accessionNumber',
  metadataset: 'analog',
  component: 'p-text-field',
  label: 'Accession number',
  value: ''
}
```

#### JSON-LD example

```json
"opaque:cco_accessionNumber": [ "XA1234" ]
```

### Call number / Shelf mark

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :x: | :heavy_check_mark: | :heavy_check_mark: | 

#### Description

Piece identifier, such as a call or other type of number.

#### Form definition examples

```js
{
  predicate: 'bf:shelfMark',
  metadataset: 'analog',
  component: 'p-text-field',
  multiplicable: true,
  label: 'Call number',
  value: ''
}
```

#### JSON-LD example

```json
"bf:shelfMark": [ "XA1234" ]
```

### Physical location

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :x: | :heavy_check_mark: | :heavy_check_mark: | 

#### Description

Location in the holding agency where the item is shelved or stored.

#### Form definition examples

```js
{
  predicate: 'bf:physicalLocation',
  metadataset: 'analog',
  component: 'p-text-field',
  label: 'Physical location',
  value: ''
}
```

#### JSON-LD example

```json
"bf:physicalLocation": [
  {
    "@value": "Some Collection, Some institution",
    "@language": "eng"
  }
]
```

### Inscription

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :x: | :heavy_check_mark: | :heavy_check_mark: | 

#### Description

All marks or written words added to the object at the time of production or in its subsequent
history, including signatures, dates, dedications, texts, and colophons, as well as marks, such as the
stamps of silversmiths, publishers, or printers.

#### Form definition examples

```js
{
  predicate: 'vra:hasInscription',
  metadataset: 'analog',
  component: 'select',
  vocabulary: 'https://phaidra.org/vocabularies/stamp/',
  label: 'Stamp',
  value: '',
}
```

```js
{
  predicate: 'vra:hasInscription',
  metadataset: 'analog',
  component: 'p-text-field',
  multiline: true,
  multiplicable: true,
  multilingual: true,
  label: 'Inscription',
  value: '',
  language: ''
}
```

#### JSON-LD example

:exclamation: The text should probably be under vra:text but it does not bring much (?) so I stay with rdfs:label

```json
"vra:hasInscription": [ 
  {
    "@type": "vra:Inscription",
    "rdfs:label": {
      "@value": "I was here. F.",
      "@language": "eng"
    }
  },
  {
    "@type": "vra:Inscription",
    "rdfs:label": {
      "@value": "Aus dem Nachlass Frh. Heinrich v. Ferstel",
      "@language": "deu"
    }
  }
]
```

### Material

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :x: | :heavy_check_mark: | :heavy_check_mark: | 

#### Description

The substance of which a work or an image is composed. 

#### Form definition examples

```js
{
  predicate: 'vra:material',
  type: 'vra:Material',
  metadataset: 'analog',
  component: 'p-text-field',
  multilingual: true,
  multiplicable: true,
  label: 'Material description',
  value: '',
  language: ''
}
```

#### JSON-LD example

```json
"vra:material": [
    {
      "@type": "vra:Material",
      "rdfs:label": {
        "@value": "celluloid",
        "@language": "deu"
      }
    }
]
```

### Technique

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | 

#### Description

The production or manufacturing processes, techniques, and methods incorporated in the
fabrication or alteration of the work or image.

#### Form definition examples

```js
{
  predicate: 'vra:technique',
  type: 'vra:Technique',
  metadataset: 'analog',
  component: 'select',
  vocabulary: 'getty-aat-photo',
  label: 'Technique',
  value: 'http://vocab.getty.edu/aat/300162056',
  rdfslabels: {}
}
```

```js
{
  predicate: 'vra:technique',
  type: 'vra:Technique',
  metadataset: 'analog',
  component: 'p-text-field',
  multilingual: true,
  multiplicable: true,
  label: 'Technique',
  value: '',
  language: ''
}
```

#### JSON-LD example

```json
"vra:hasTechnique": [
    {
      "@type": "vra:Technique",
      "rdfs:label": {
        "@value": "mural painting",
        "@language": "eng"
      },
      "skos:exactMatch": "http://vocab.getty.edu/aat/300178677"
    },
    {
      "@type": "vra:Technique",
      "rdfs:label": {
        "@value": "in mehreren Schichten aufgebaut",
        "@language": "deu"
      }
    }
]
```

### Width

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :x: | :heavy_check_mark: | :heavy_check_mark: | 

#### Description

The width of the item.

#### Form definition examples

```js
{
  predicate: 'schma:width',
  metadataset: 'analog',
  component: 'p-dimension',
  label: 'Width',
  unitCode: 'CMT',
  value: ''
}
```

#### JSON-LD example

```json
"schema:width": {
  "@type": "schema:QuantitativeValue",
  "schema:unitCode": "CMT",
  "schema:value": "10"
}
```

### Height

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :x: | :heavy_check_mark: | :heavy_check_mark: | 

#### Description

The height of the item.

#### Form definition examples

```js
{
  predicate: 'schma:height',
  metadataset: 'analog',
  component: 'p-dimension',
  label: 'Height',
  unitCode: 'CMT',
  value: ''
}
```

#### JSON-LD example

```json
"schema:height": {
  "@type": "schema:QuantitativeValue",
  "schema:unitCode": "CMT",
  "schema:value": "10"
}
```

### Depth

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :x: | :heavy_check_mark: | :heavy_check_mark: | 

#### Description

The depth of the item.

#### Form definition examples

```js
{
  predicate: 'schma:depth',
  metadataset: 'analog',
  component: 'p-dimension',
  label: 'Depth',
  unitCode: 'CMT',
  value: ''
}
```

#### JSON-LD example

```json
"schema:depth": {
  "@type": "schema:QuantitativeValue",
  "schema:unitCode": "CMT",
  "schema:value": "10"
}
```

### Weight

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :x: | :heavy_check_mark: | :heavy_check_mark: | 

#### Description

The weight of the product or person.

#### Form definition examples

```js
{
  predicate: 'schma:weight',
  metadataset: 'analog',
  component: 'p-dimension',
  label: 'Weight',
  unitCode: 'KGM',
  value: ''
}
```

#### JSON-LD example

```json
"schema:weight": {
  "@type": "schema:QuantitativeValue",
  "schema:unitCode": "KGM",
  "schema:value": "10"
}
```

## Provenance

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :x: | :heavy_check_mark: | :x: | 

#### Description

A statement of any changes in ownership and custody of the resource since its creation that are significant for its authenticity, integrity, and interpretation. The statement may include a description of any changes successive custodians made to the resource.

#### Form definition examples

```js
{
  predicate: 'dcterms:provenance',
  metadataset: 'analog',
  component: 'p-text-field',
  multiline: true,
  multilingual: true,
  label: 'Provenance',
  value: '',
  language: ''
}
```

#### JSON-LD example

```json
"dctems:provenance": [
  {
    "@type": "dcterms:ProvenanceStatement",
    "rdfs:label": {
      "@value": "bla bla bla",
      "@language": "deu"
    }
  }
]
```

## Georeference

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :x: | :heavy_check_mark: | :heavy_check_mark: | 

#### Description

#### Form definition examples

```js
{
  predicate: 'dcterms:spatial',
  metadataset: 'analog',
  component: 'p-gbv-suggest-getty',
  voc: 'tgn',
  label: 'Place',
  value: '',
  preflabels: {},
  rdfslabels: {}
}
```

```js
{
  predicate: 'dcterms:spatial',
  metadataset: 'analog',
  inputtype: 'p-text-field',
  multilingual: true,
  multiplicable: true,
  label: 'Place (local name)',
  value: '',
  language: ''
}
```

#### JSON-LD example

```json
"dcterms:spatial": [
 {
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
 },
 {
  "@type": "schema:Place",
  "rdfs:label": [
    {
       "@value": "Klokotnica",
       "@language": "sla"
    }
  ]
 }
]
```

## Technical

### Subtitle language

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :x: | 

#### Description

Languages in which subtitles/captions are available.

#### Form definition examples

```js
TODO
```

#### JSON-LD example

```json
"schema:subtitleLanguage": [
  "eng", "deu"
]
```

### Available language

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :x: | 

#### Description

A language someone may use with or at the item, service or place.

#### Form definition examples

```js
TODO
```

#### JSON-LD example

```json
"schema:availableLanguage": [
  "eng", "deu"
]
```

### Sound characteristic

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :x: | 

#### Description

Technical specification relating to the encoding of sound in a resource.

#### Form definition examples

```js
TODO
```

#### JSON-LD example

```json
"bf:soundCharacteristic": [
  "DD 1.0 Mono"
]
```
	
### Duration

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :heavy_check_mark: | :x: | 

#### Description

The duration of the item (movie, audio recording, event, etc.) in [ISO 8601 date format](https://en.wikipedia.org/wiki/ISO_8601#Durations).

#### Form definition examples

```js
TODO
```

#### JSON-LD example

```json
"schema:duration": "PT4M5S"
```

### File name

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :x: | :x: | 

#### Description

The name of the file containing the Resource.

#### Form definition examples

```js
{
  predicate: 'ebucore:filename',
  metadataset: 'digital',
  component: 'p-text-field',
  label: 'Filename',
  value: ''
}
```

#### JSON-LD example

```json
"ebucore:filename": "test.jpg"
```

### MIME type

| Digital | Analog | Subject |
| :----: | :----: | :----: |
| :heavy_check_mark: | :x: | :x: | 

#### Description

To specify the Mime type of a Resource.

#### Form definition example

```js
{
  predicate: 'ebucore:hasMimeType',
  metadataset: 'digital',
  component: 'p-select',
  vocabulary: 'mime-types',
  label: 'MIME type',
  value: 'image/tiff'
}
```

#### JSON-LD example

```json
"ebucore:hasMimeType": "image/tiff"
```

# Namespaces	

| Vocabulary Name        | Abbreviation           | Vocabulary URL  |
| ------------- | ------------- | ----- |
| Phaidra | phaidra | https://phaidra.org/ns/ |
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
| RDA Unconstrained | rdau | http://rdaregistry.info/Elements/u/ |
| The RDF Concepts Vocabulary (RDF) | rdf | http://www.w3.org/1999/02/22-rdf-syntax-ns# |
| RDF Schema 1.1 | rdfs | https://www.w3.org/TR/rdf-schema/ |
| MARC Code List for Relators | relators | http://id.loc.gov/vocabulary/relators |
| Schema.org | schema |	http://schema.org/ |
| SKOS Simple Knowledge Organization System | skos | http://www.w3.org/2004/02/skos/core# |
| SKOS Simple Knowledge Organization System eXtension for Labels | skosxl | http://www.w3.org/2008/05/skos-xl |
| Standard Identifiers Scheme | identifiers | http://id.loc.gov/vocabulary/identifiers |
| The Funding, Research Administration and Projects Ontology | frapo | http://purl.org/cerif/frapo |
| EBUCore - the Dublin Core for media | ebucore | http://www.ebu.ch/metadata/ontologies/ebucore/ebucore |

# Resources
* [Samvera MODS to RDF Working Group: MODS to RDF Mapping Recommendations](https://goo.gl/SGCfev)
* [Predicate decision tree](https://docs.google.com/document/d/1oMvVlGuBwD5U1251oxNmTZn7WgkNTj6tF-k1hOYjnac/edit)
* [Notes to BIBFRAME title use](https://www.loc.gov/bibframe/docs/pdf/bf2-titles-march2017.pdf)
* [VRA Core](http://www.core.vraweb.org/)  
  * [imageOf example](http://core.vraweb.org/examples/html/example029_full.html)  
  * [TTL example](https://github.com/mixterj/VRA-RDF-Project/blob/master/data/sample/ttl/record2.ttl)
  * [Mapping of fcrepo3 attributes](https://github.com/fcrepo4-exts/migration-utils)