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
<https://example.org/objects/1> relators:art <http://www.example.org/names/1> ;
				relators:ltg <http://www.example.org/names/1> .
<http://www.example.org/names/1> a foaf:Person ;
				     foaf:name "Bellows, George" ;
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

Other resources:
* https://www.loc.gov/bibframe/docs/pdf/bf2-titles-march2017.pdf