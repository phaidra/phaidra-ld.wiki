## Object model

![ThesisOverview](https://github.com/phaidra/phaidra-ld/blob/master/ThesisOverview.svg)

## Imported metadata

| Field | Maps to predicate | Comment |
| :---- | :---- | :---- |
| title | dce:title | in language of `lang` |
| title_eng | dce:title | bf:variantType: translated - or rather subtype it? |
| title_ger | dce:title | bf:variantType: translated - or rather subtype it? |
| title_deckblatt | dce:title | use as mainMember title if available? |
| creator | role:aut (Author/AutorIn) | firstname/lastname ? |
| matnr | role:aut -> skos:exactMatch | |
| studienid | role:aut -> skos:exactMatch | |
| keywords | dce:subject | in language of `lang` |
| keywords_eng | dce:subject |
| abstract | bf:note | in language of `lang` Subtype as abstract? |
| abstract_eng | bf:note | in language of `lang` Subtype as abstract? |
| klassifikation | dcterms:subject | BKL |
| betreuer | role:adviser (Adviser/BetreuerIn) | |
| mitbetreuer | new role Co-Adviser/MitbetreuerIn | |
| begut_1 | new role (reviewer currently translated as 'KritikerIn') |  |
| begut_2 | new role (second reviewer) |  |
| date_issue | :question: | "date of publication" from the cover |
| date_beurteilung | :question:  | | is added later | 
| pages | schema:numberOfPages | |
| lang | dcterms:language | |
| thesis_type | edm:hasType | [Thesis type vocabulary](#thesis-type-vocabulary) |
|| role:dgg (degree granting institution) | create vocabulary and link draft of our org ontology |

## Decisions

* We'll subtype the "main theses file" member, the relationship stays the same "pcdm:hasMember"
* We will not duplicate any metadata in the member objects - except for main theses title
* Members not in search results, only containers - but ev list them in containers's search result box

## Thesis type vocabulary

| Value DE| Value EN ? | skos:closeMatch |
| :---- | :---- | :---- |
| Diplomarbeit | Diplomarbeit | http://d-nb.info/gnd/4012400-9 |
| Masterarbeit | Masterarbeit | http://d-nb.info/gnd/1105859770 |
| Master-Thesis (ULG) | Master-Thesis (ULG) | |
| Dissertation | Dissertation | http://d-nb.info/gnd/4012494-0 |
| Magisterarbeit | Magisterarbeit | http://d-nb.info/gnd/4168514-3 |

## Container JSON-LD example

Noch nicht angepasst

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
                  "@value": "mustermann"
                }
              ],
              "schema:givenName": [
                {
                  "@value": "erika"
                }
              ],
              "skos:exactMatch": [
                "studentid:a12345"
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
        "bf:note": [
          {
            "@type": "bf:Note",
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
                    "08.31"
                ]
                
            }
        ],
        "dcterms:language": [
          "deu"
        ],
        "dcterms:type": [
          "http://purl.org/coar/resource_type/c_bdcc"
        ],
        "dcterms:issued": [
          "2018-10-29"
        ]
      }
    }
  }
}

```