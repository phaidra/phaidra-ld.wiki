# Metadata structure - Picture

Assume we digitized this photography:

![nicholas](https://github.com/phaidra/phaidra-ld/blob/master/nicholas.png)

In natural language, a short description could look like this:

A digitized photography of a mural painting from St. John the Babtist Church in Çavuşin, modern Turkey. It depicts St. Nicholas, an early Christian bishop. The photography was taken by Jeannine Le Brun in 1965 and was digitized in 2016 as part of the collection of The Digital Research Archive for Byzantium (DiFaB)...

...or in general, we're trying to answer the basic questions:

* What is on the picture?
* Since it's a painting: Who painted it and when? What technique was used?
* Who took the photography and when? What technique was used?
* Who digitized it, when and how? Who holds the rights and what license applies?
* Where is/was the painting?

Some questions target the digital object itself, some the analog object it was derived from, and some it's subject (the artwork which it represents, in this case). Since some of these layers might require the same metadata (eg author, dimensions, temporal coverage), we should to split them accordingly.

**Digital Object Metadata** - metadata describing the digital object

Example:
* persistent identifier
* owner
* license
* format
* upload date
* title
* description
* roles
* "links" to analog object metadata and subject metadata
* description of the digitizing process
* size
* ...etc

**Analog Object Metadata** - if the digital object isn't born digital, these additional metadata describe the analogue object which was digitized

Example:
* identifier
* description
* location
* roles
* production technique
* material
* ...etc

**Subject Metadata** - concepts related to the digital object, or the work it represents

* title
* description
* location
* roles
* production technique
* material
* ...etc

What metadata an object contains might depend on it's type and content. Some examples:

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

# Metadata structure - Container object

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