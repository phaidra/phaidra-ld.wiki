## type
dcterms:type vs edm:hasType vs subject

dcterms:type: form (image, audio)
edm:hasType: form in more detail (scientific article, master thesis)
subject: content (sci-fi movie)

noir movie, poetry, ballad: both?

## roles
```
role:aut {
  schema:person
}
```

```
event {
  Event (subtyped... photographed)
  actor
  date
  place
}
```

## digitized object

should we somehow express the fact that the object from which the digital object was derived from was actually digitized?