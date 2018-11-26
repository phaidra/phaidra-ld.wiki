## Object model

![ThesisOverview](https://github.com/phaidra/phaidra-ld/blob/master/ThesisOverview.svg)

## Imported metadata

| Field | Maps to predicate | Comment |
| :---- | :---- | :---- |
| title | dce:title | in language of `lang` |
| title_eng | dce:title | `"@type": "bf:ParallelTitle"` |
| title_ger | dce:title | `"@type": "bf:ParallelTitle"` |
| title_deckblatt | dce:title | use as mainMember title if available |
| creator | role:aut (Author/AutorIn) | firstname/lastname ? |
| matnr | role:aut -> skos:exactMatch | Not public! |
| studienid | :question: | |
| keywords | dce:subject | in language of `lang` |
| keywords_eng | dce:subject |
| abstract | bf:note | in language of `lang` Subtype as abstract? |
| abstract_eng | bf:note | in language of `lang` Subtype as abstract? |
| klassifikation | dcterms:subject | BKL |
| betreuer | role:adviser (Adviser/BetreuerIn) | |
| mitbetreuer | new role Co-Adviser/MitbetreuerIn | |
| begut_1 | new role Assessor | we have reviewer already, currently translated as 'KritikerIn', also it's called Assessor in othes |
| begut_2 | new role Assessor | we have reviewer already, currently translated as 'KritikerIn', also it's called Assessor in othes |
| date_issue | dc:issued | "date of publication" from the cover |
| date_beurteilung | :question:  | | is added later. Is not shown in othes, so we probably don't need it here. | 
| pages | schema:numberOfPages | |
| lang | dcterms:language | |
| thesis_type | edm:hasType | [Thesis type vocabulary](#thesis-type-vocabulary) |
|| role:dgg (degree granting institution) | create vocabulary and link draft of our org ontology |

## Decisions

* We'll subtype the "main theses file" member, the relationship stays the same "pcdm:hasMember"
* We will not duplicate any metadata in the member objects - except for main theses title
* Members not in search results, only containers - but ev list them in containers's search result box

Hopla2 meeting 26.11.2018
* assessor - in othes it's explicitly "Assessor" and "2. Assessor". But it seems we don't need a new role ("co-assessor"), just the order.
* adviser - there can be more advisers and more co-advisers. In principle, a specific co-adviser is related to a specific adviser, but we don't have to reflect that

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
        "dce:title": [
            {
              "@type": "bf:Title",
              "bf:mainTitle": [
                {
                  "@language": "eng",
                  "@value": "example title"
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
        "role:aut": [
            {
              "@type": "schema:Person",
              "schema:familyName": [
                {
                  "@value": "Mustermann"
                }
              ],
              "schema:givenName": [
                {
                  "@value": "Erika"
                }
              ],
              "skos:exactMatch": [
                !"studentid predicate:a12345"
              ]
            }
        ],
        !"studienid predicate": [
          "117400360668619901032018"
        ],
        !"org predicate": [
          !"department ID"
        ],
        "role:adviser": [
            {
              "@type": "schema:Person",
              "schema:familyName": [
                {
                  "@value": "Mustermann"
                }
              ],
              "schema:givenName": [
                {
                  "@value": "Max"
                }
              ]
            }
        ],
        "bf:note": [
          {
            !"@type": "bf:Note",
            "rdfs:label": [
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
            "rdfs:label": [
              {
                "@language": "eng",
                "@value": "keyword / testing / tester"
              }
            ]
          }
        ],
        "dcterms:subject": [
            {
                "@type": "skos:Concept",
                "rdfs:label": [
                    {
                        "@language": "deu",
                        "@value": "Metaphysik, Ontologie"
                    }
                ],
                "skos:exactMatch": [
                    "http://uri.gbv.de/terminology/08.31"
                ]
                
            }
        ],
        "dcterms:language": [
          "deu"
        ],
        "dcterms:type": [
          "http://purl.org/coar/resource_type/c_bdcc"
        ],
        "edm:hasType": [
          "https://vocab.phaidra.org/vocabularies/thesis_type/3" 
        ],
        "dcterms:issued": [
          "2018-10-29"
        ]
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
                  "@value": "same as thesis title"
                }
              ]
            }
        ],
        "schema:numberOfPages": [
          "22"
        ],
        "ebucore:filename": [
          "my_thesis.pdf"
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

## Member JSON-LD example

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
                  "@value": "example attachment title"
                }
              ]
            }
        ],
        "role:aut": [
            {
              "@type": "schema:Person",
              "schema:familyName": [
                {
                  "@value": "Mustermann"
                }
              ],
              "schema:givenName": [
                {
                  "@value": "Erika"
                }
              ],
              "skos:exactMatch": [
                !"studentid predicate:a12345"
              ]
            }
        ],
        "bf:note": [
          {
            "@type": "bf:Note",
            "rdfs:label": [
              {
                "@language": "eng",
                "@value": "example attachment description"
              }
            ]
          }
        ],
        "dce:subject": [
          {
            "@type": "skos:Concept",
            "rdfs:label": [
              {
                "@language": "eng",
                "@value": "keyword / testing / tester"
              }
            ]
          }
        ],
        "dcterms:subject": [
            {
                "@type": "skos:Concept",
                "rdfs:label": [
                    {
                        "@language": "deu",
                        "@value": "Mittelalterliche Philosophie"
                    }
                ],
                "skos:exactMatch": [
                    "http://uri.gbv.de/terminology/08.33"
                ]
                
            }
        ],
        "dcterms:language": [
          "deu"
        ],
        "dcterms:type": [
          "http://purl.org/coar/resource_type/c_8544"
        ],
        "dcterms:issued": [
          "2018-10-29"
        ],
        "schema:numberOfPages": [
          "5"
        ],
        "ebucore:filename": [
          "my_lecture.pdf"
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