## Object model

![ThesisOverview](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/ThesisOverview.svg)

## Imported metadata

| Field (HoPla system) | Maps to predicate | Comment |
| :---- | :---- | :---- |
| title | dce:title | in language of `lang` |
| title_eng | dce:title | `"@type": "bf:ParallelTitle"` |
| title_ger | dce:title | `"@type": "bf:ParallelTitle"` |
| title_deckblatt | dce:title | use as mainMember title if available |
| creator | role:aut (Author/AutorIn) | firstname/lastname ? |
| studienid | frapo:isOutputOf | skos:notation: spl-26-593-412 |
| fakultaet | rdax:P00009 | |
| keywords | dce:subject | in language of `lang` |
| keywords_eng | dce:subject |
| abstract | bf:note | in language of `lang` `"@type": "bf:Summary"` |
| abstract_eng | bf:note | in language of `lang` `"@type": "bf:Summary"` |
| klassifikation | dcterms:subject | BKL |
| betreuer | role:adviser (Adviser/BetreuerIn) | |
| mitbetreuer | new role Co-Adviser/MitbetreuerIn | |
| begut_1 | new role Assessor | we have reviewer already, currently translated as 'KritikerIn', also it's called Assessor in othes |
| begut_2 | new role Assessor | we have reviewer already, currently translated as 'KritikerIn', also it's called Assessor in othes |
| date_issue | dc:issued | "date of publication" from the cover |
| pages | schema:numberOfPages | |
| lang | dcterms:language | |
| thesis_type | edm:hasType | [Thesis type vocabulary](#thesis-type-vocabulary) |
|| role:dgg (degree granting institution) | create vocabulary and link draft of our org ontology |

## Decisions

* We'll subtype the "main theses file" member, the relationship stays the same "pcdm:hasMember"
* We will not duplicate any metadata in the member objects - except for main theses title
* Members not in search results, only containers - but ev list them in containers's search result box

Hopla2 meeting 26.11.2018
* assessor - in othes it's explicitly "Assessor" and "2. Assessor". But it seems we don't need a new role ("co-assessor"). Confirmed on 28.1.2019 - both assessors have the same role.
* adviser - there can be more advisers and more co-advisers. In principle, a specific co-adviser is related to a specific adviser, but we don't have to reflect that. Confirmed on 28.1.2019.

## Thesis type vocabulary

| Value DE| Value EN ? | skos:closeMatch |
| :---- | :---- | :---- |
| Diplomarbeit | Diplomarbeit | http://d-nb.info/gnd/4012400-9 |
| Masterarbeit | Masterarbeit | http://d-nb.info/gnd/1105859770 |
| Master-Thesis (ULG) | Master-Thesis (ULG) | |
| Dissertation | Dissertation | http://d-nb.info/gnd/4012494-0 |
| Magisterarbeit | Magisterarbeit | http://d-nb.info/gnd/4168514-3 |
| Habilitation | Habilitation | http://d-nb.info/gnd/4158652-9 |

## Container JSON-LD example

```json
{
  "metadata": {
    "json-ld": {
      "container": {
        "dce:title": [
          {
            "@type": "bf:Title",
            "bf:mainTitle": [
              {
                "@language": "deu",
                "@value": "titel beispiel"
              }
            ],
            "bf:subtitle": [
              {
                "@language": "deu",
                "@value": "untertitel beispiel"
              }
            ]
          },
          {
            "@type": "bf:ParallelTitle",
            "bf:mainTitle": [
              {
                "@language": "eng",
                "@value": "translated title"
              }
            ],
            "bf:subtitle": [
              {
                "@language": "eng",
                "@value": "translated subtitle"
              }
            ]
          }
        ],
        "role:aut": [
          {
            "@type": "schema:Person",
            "schema:familyName": [
              {
                "@value": "mustermann"
              }
            ],
            "schema:givenName": [
              {
                "@value": "erika"
              }
            ]
          }
        ],
        "role:adviser": [
          {
            "@type": "schema:Person",
            "schema:familyName": [
              {
                "@value": "mustermann"
              }
            ],
            "schema:givenName": [
              {
                "@value": "max"
              }
            ]
          }
        ],
        "role:coadviser": [
          {
            "@type": "schema:Person",
            "schema:familyName": [
              {
                "@value": "mustermann"
              }
            ],
            "schema:givenName": [
              {
                "@value": "max"
              }
            ]
          }
        ],
        "role:assessor": [
          {
            "@type": "schema:Person",
            "schema:familyName": [
              {
                "@value": "mustermann"
              }
            ],
            "schema:givenName": [
              {
                "@value": "max"
              }
            ]
          }
        ],
        "edm:hasType": [
          {
            "@type": "skos:Concept",
            "skos:prefLabel": [
              {
                "@language": "deu",
                "@value": "Masterarbeit"
              }
            ],
            "skos:exactMatch": [
              "https://pid.phaidra.org/vocabulary/P2YP-BMND"
            ]
          }
        ],
        "rdax:P00009": [
          {
            "@type": "aiiso:Faculty",
            "skos:prefLabel": [
              {
                "@value": "Fakultät für Informatik",
                "@language": "deu"
              }
            ],
            "skos:exactMatch": [
              "https://pid.phaidra.org/univie-org/WWYA-96YK"
            ]
          }
        ],
        "frapo:isOutputOf": [
          {
            "@type": "aiiso:Programme",
            "skos:prefLabel":[ 
              {
                "@value": "LA Musikerziehung LA Physik (ASVS)",
                "@language": "deu"
              }
            ],
            "skos:notation": [
              "spl-26-593-288"
            ]
          }
        ],
        "bf:note": [
          {
            "@type": "bf:Summary",
            "skos:prefLabel": [
              {
                "@language": "eng",
                "@value": "example abstract"
              }
            ]
          }
        ],
        "dce:subject": [
          {
            "@type": "skos:Concept",
            "skos:prefLabel": [
              {
                "@language": "eng",
                "@value": "keyword biologie"
              }
            ]
          }
        ],
        "dcterms:subject": [
          {
            "@type": "skos:Concept",
            "skos:prefLabel": [
              {
                "@language": "deu",
                "@value": "Pharmazeutische Biologie"
              }
            ],
            "skos:exactMatch": [
              "bkl:44.41"
            ]
          }
        ]
      }
    }
  }
}

```

## Thesis PDF JSON-LD example

In most of the cases when someone/something asks for PDS metadata this should be automatically merged with the container metadata.

```json
{
  "metadata": {
    "json-ld": {
      "dce:title": [
        {
          "@type": "bf:Title",
          "bf:mainTitle": [
            {
              "@language": "eng",
              "@value": "title deckblatt, falls vorhanden"
            }
          ],
          "bf:subtitle": [
            {
              "@language": "eng",
              "@value": "example subtitle"
            }
          ]
        }
      ],
      "dcterms:language": [
        "deu"
      ],
      "dcterms:type": [
        {
          "@type": "skos:Concept",
          "rdfs:label": [
            {
              "@language": "deu",
              "@value": "text"
            }
          ],
          "skos:exactMatch": [
            "http://purl.org/coar/resource_type/c_18cf"
          ]
        }
      ],
      "dcterms:issued": [
        "2018-10-29"
      ],
      "schema:numberOfPages": [
        "60"
      ],
      "ebucore:filename": [
        "test.pdf"
      ],
      "ebucore:hasMimeType": [
        "application/pdf"
      ],
      "edm:rights": [
        "http://rightsstatements.org/vocab/InC/1.0/"
      ]
    }
  }
}

```

## See also

[Phaidra RDF profile draft](https://github.com/phaidra/phaidra-ld/wiki/Metadata-fields)

[Thesis model example (University of Notre Dame)](https://wiki.duraspace.org/display/samvera/Model+Sharing%3A+Thesis)

[Thesis model example](https://docs.google.com/document/d/15x6g9cm16IP0gcXDyxNjFb8egbeBeHLJ3yb2rob6Bm4/mobilebasic)

[Thesis model example (Oregon State University)](https://github.com/duraspace/pcdm/wiki/Multi-File-Dissertation-or-Thesis)

[PCDM](https://github.com/duraspace/pcdm/wiki)