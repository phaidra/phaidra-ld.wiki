:exclamation: :exclamation: :exclamation: This specification is a draft :exclamation: :exclamation: :exclamation: 

* [An example](#an-example)
* [Metadata types](#metadata-types)
* [More examples](#more-examples)

# An example

Assume we digitized this photography:

![nicholas](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/nicholas.png)

In natural language, a short description could look like this:

A digitized photography of a mural painting from St. John the Babtist Church in Çavuşin, modern Turkey. It depicts St. Nicholas, an early Christian bishop. The photography was taken by Jeannine Le Brun in 1965 and was digitized in 2016 as part of the collection of The Digital Research Archive for Byzantium (DiFaB)...

...or in general, we're trying to answer some basic questions:

* What is on the picture?
* Since it's a painting: Who painted it and when? What technique was used?
* Who took the photography, when and where? What technique was used?
* Who digitized it, when and how? Who holds the rights and what license applies?

Some questions target the digital object itself, some the analogue object it was derived from, and some it's subject (the artwork which it represents, in this case). Since some of these layers might require the same metadata (eg author, dimensions, temporal coverage), we should separate them accordingly.

# Metadata types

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
* "links" to analogue object metadata and subject metadata
* description of the digitizing process
* size
* ...etc

**Analogue Object Metadata** - if the digital object isn't born digital, these additional metadata describe the analogue object which was digitized

Example:
* identifier
* description
* location
* roles
* production technique
* material
* ...etc

**Subject Metadata** - information related to the subject of the digital object (eg the artwork it represents) but using dcterms:subject pointing to an existing (local or external) concept should be preferred (especially for cases where this concept should be re-used).

Example:
* title
* description
* location
* roles
* production technique
* material
* ...etc

# More examples

What metadata an object contain might depend on it's type and content.

### Digitized photography

- digital object metadata
- analogue object metadata
- subject metadata

![PhaidraMetadataSchemaPicture](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/PhaidraMetadataSchemaPicture.svg)

As the example demonstrates, we might need subject metadata, otherwise it's not clear whether eg. dimensions describe the dimensions of the photography or of the photographed object.

### Digitized book

- digital object metadata
- analogue object metadata

Since the digital object represents the physical book (which only represents itself), there is no mishmash in what dimensions refer to, or what the description is describing. Hence me might not need subject metadata.

### Scientific article

- digital object metadata

Likely, a digital born object. It does not need analogue object metadata (since there is no analogue object) and probably does not need subject metadata (since we only want to point out that the subject of the digital object is "mathematics", but we don't need to describe the subject itself).

### Research data

- digital object metadata
- subject metadata

If these are eg. GML (Geography Markup Language) files taken at an archaeological site, then subject metadata might be useful to describe the subject (the archaeological site) in more detail.

# Container object

In cases, where multiple digital objects are components of a larger, closely related set (eg. audio files and cover pictures taken while digitizing a tape or multiple audio channels taken when recording a single music piece), container object might be practical, since the constituents will be presented in the context of container's metadata.
Unlike in a collection, user can only create a container from his/her own digital objects.

![PhaidraMetadataSchemaContainer](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/PhaidraMetadataSchemaContainer.svg)