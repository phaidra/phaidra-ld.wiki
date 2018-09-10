# Metadatastructure

**Digital Object Metadata** - all metadata available for the digital object (including administrative metadata)

**Analog Object Metadata** - if the digital object isn't born digital, these additional metadata describe the analogue object which was digitized

**Subject Metadata** - for both, digital born and digitized objects, these metadata add additional layers of metadata. These do not directly describe the digital or analogue object itself, but rather concepts related to it, especially in cases, where it might not be clear what the metadata relate to.

What metadata an object contains depends on it's type and content. Some examples:

### Digitized photography
- digital object metadata
- analog object metadata
- subject metadata

Here we might need subject metadata, otherwise it's not clear whether eg dimensions describe the dimensions of the photography or the photographed object.

### Digitized book
- digital object metadata
- analog object metadata

Metadata about the book can probably be expressed in analog object metadata without the need for subject metadata.

A PDF article:
- digital object metadata

Research data:
- digital object metadata
- subject metadata

![PhaidraMetadataSchemaPicture](https://github.com/phaidra/phaidra-ld/blob/master/PhaidraMetadataSchemaPicture.jpg)

# Metadatastructure - Container object

![PhaidraMetadataSchemaContainer](https://github.com/phaidra/phaidra-ld/blob/master/PhaidraMetadataSchemaContainer.jpg)

### Title

```json
"dce.title": [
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