### GET http://oes.example.com/suggest&q=wien

```json
"wien": [
  {
   "@type":"ns:State",
   "label": [
     {
       "@value": "Vienna",
       "@language": "eng"
     },
     {
       "@value": "Wien",
       "@language": "deu"
     }
   ],
   "parents": [
     {
       "@value": "Vienna--Vienna--Austria",
       "@language": "eng"
     },
     {
       "@value": "Wien--Wien--Österreich",
       "@language": "deu"
     }
   ],
   "skos:exactMatch": "https://someontology/taxon/123vienna"
  },
  {
   "@type":"mynamespace:MyAnimals",
   "skos:prefLabel": {
     "@value": "My Unicorn",
     "@language": "eng"
   }
  }
]