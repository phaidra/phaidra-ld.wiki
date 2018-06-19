Welcome to the phaidra-ld wiki!

Main resources:
* [Samvera MODS to RDF Working Group: MODS to RDF Mapping Recommendations](https://docs.google.com/document/d/1ffCyIirUkESLefBehafbacsLb_Rq7KJbTxxeoQCyLpw)

### Title vs Subtitle

The Samvera mapping just merges subtitle into title, but I think it won't hurt to keep it separately as well.

```ttl
<https://example.org/objects/1> dce:title <https://example.org/titles/1> .

<https://example.org/titles/1> a bf:Title ;
                               rdfs:label "The wintermind : William Bonk and American letters" ;
                               bf:mainTitle  "The wintermind" ;
                               bf:subtitle "William Bonk and American letters" .
```

Other resources:
* https://www.loc.gov/bibframe/docs/pdf/bf2-titles-march2017.pdf