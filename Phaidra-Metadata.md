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

Some questions target the digital object itself, some another objects, eg the photographer, the analogue object which was digitized or the artwork which the digital object represents.

TODO

# Container object

In cases, where multiple digital objects are components of a larger, closely related set (eg. audio files and cover pictures taken while digitizing a tape or multiple audio channels taken when recording a single music piece), container object might be practical, since the constituents will be presented in the context of container's metadata.
Unlike in a collection, user can only create a container from his/her own digital objects.

![PhaidraMetadataSchemaContainer](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/PhaidraMetadataSchemaContainer.svg)