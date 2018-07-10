o:1 (Container)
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
    "edm": "http://www.europeana.eu/schemas/edm/",
    "pcdm": "http://pcdm.org/models#",
    "fedora": "info:fedora/fedora-system:def/model#"
  },
  "@id": "https://phaidra.univie.ac.at/o:1",
  "fedora:hasModel": "info:fedora/cmodel:Container",
  "dce.title": [
    {
      "@type": "bf:Title",
      "@language": "eng",
      "bf:mainTitle": "This is the container title"
    }
  ],
  "bf:note": [
    {
      "@type": "bf:Note",
      "@language": "eng",
      "rdfs:label": "This is some general description of the container"
    },
    {
      "@type": "bf:Note",
      "rdfs:label": "And this is my bioassay",
      "bf:noteType": "bioassay"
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
  "dcterms:type": "http://purl.org/coar/resource_type/c_1843",
  "pcdm:hasMember": "https://phaidra.univie.ac.at/o:2",
  "pcdm:hasMember": "https://phaidra.univie.ac.at/o:3",
  "dcterms:subject": "http://purl.obolibrary.org/obo/MONDO_0001657"
}
```

o:2 (PDF)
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
    "edm": "http://www.europeana.eu/schemas/edm/",
    "pcdm": "http://pcdm.org/models#",
    "fedora": "info:fedora/fedora-system:def/model#"
  },
  "@id": "https://phaidra.univie.ac.at/o:2",
  "fedora:hasModel": "info:fedora/cmodel:PDFDocument",
  "dce.title": [
    {
      "@type": "bf:Title",
      "@language": "eng",
      "bf:mainTitle": "This is the PDF title"
    }
  ],
  "bf:note": [
    {
      "@type": "bf:Note",
      "@language": "eng",
      "rdfs:label": "This is the PDF description"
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
  "dcterms:type": "http://purl.org/coar/resource_type/c_beb9"
}
```

o:3 (CSV)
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
    "edm": "http://www.europeana.eu/schemas/edm/",
    "pcdm": "http://pcdm.org/models#",
    "fedora": "info:fedora/fedora-system:def/model#"
  },
  "@id": "https://phaidra.univie.ac.at/o:3",
  "fedora:hasModel": "info:fedora/cmodel:Asset",
  "dce.title": [
    {
      "@type": "bf:Title",
      "@language": "eng",
      "bf:mainTitle": "This is the CSV title"
    }
  ],
  "bf:note": [
    {
      "@type": "bf:Note",
      "@language": "eng",
      "rdfs:label": "This is CSV description"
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
  "dcterms:type": "http://purl.org/coar/resource_type/c_ddb1"
}
```