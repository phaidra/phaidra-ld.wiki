A list of resources that could be useful while working on the modelling of the RDF Phaidra Data Model.

* [Metadata](#metadata)        
     * [Application Profiles](#application-profiles)       
        * [RDF Application Profiles](#rdf-application-profiles)  
     * [User guidelines](#user-guidelines)
     * [Samvera Metadata Interest Group](#samvera-metadata-interest-group)
* [Vocabularies](#vocabularies)
     * [Where to find controlled vocabularies/thesauri](#where-to-find-controlled-vocabulariesthesauri)
     * [Criteria for selecting vocabularies for reuse or defining new terms](#criteria-for-selecting-vocabularies-for-reuse-or-defining-new-terms)
     * [RDA Value Vocabularies](#rda-value-vocabularies)
     * [PBCore Controlled Vocabularies](#pbcore-controlled-vocabularies)
     * [Local controlled vocabularies in digital repositories](#local-controlled-vocabularies-in-digital-repositories)        
          * [Local vocabulary managers](#local-vocabulary-managers)         
          * [Local controlled vocabularies](#local-controlled-vocabularies)   
     * [List wiki SKOS Datasets](#list-wiki-skos-datasets)      
* [Ontologies](#ontologies)
* [Digital repositories registries](#digital-repositories-registries)


<br />

## Metadata  
  
### Application Profiles

* [**A Collection of Application Profiles for Digital Collections**](https://dlfmetadataassessment.github.io/MetadataSpecsClearinghouse/) - 26 Metadata Guideline documents provided by 18 institutions

#### RDF Application Profiles     
     
* [**Amherst College Digital Collections**](https://acdc.amherst.edu/) - This repository holds over one hundred thousand digitized art works, photographs, manuscripts, books, and other media from the Archives & Special Collections and the library’s Art & Architecture Collection:
    * [Draft Amherst College Digital Collections Metadata Profile](https://gitlab.amherst.edu/acdc/acdc-metadata-profile#manuscript)    
* [**ARCHE, A Resource Centre for HumanitiEs**](https://arche.acdh.oeaw.ac.at/browser/) (ACDH-OeAW) - Repository for humanities-related **research data** and resources for the Austrian community:   
     * RDF-based schema: [schema](https://teiminator.acdh.oeaw.ac.at/services/owl2html.xql?owl=https://arche.acdh.oeaw.ac.at/rest/1c/da/92/76/1cda9276-a3b7-45e3-80b2-9d2dd8453068/fa/19/8f/75/fa198f75-4962-4654-99fe-5fbdeca50fa4) or [in table](https://teiminator.acdh.oeaw.ac.at/services/owl2html.xql?owl=https%3A%2F%2Fraw.githubusercontent.com%2Facdh-oeaw%2Frepo-schema%2Fmaster%2Facdh-schema.owl&format=table)
     * [Metadata Fields](https://arche.acdh.oeaw.ac.at/browser/formats-filenames-and-metadata#metadata)  
* [**Oregon Digital**](https://www.oregondigital.org/catalog/) - Collections of the University of Oregon and Oregon State University: they are comprised of unique digitized and born-digital materials including photographs, articles, sheet music, manuscripts, ephemera, and more:
     * [Oregon Digital Metadata Dictionary](https://docs.google.com/spreadsheets/d/1umwlp3wqJZjfLMig84IxX2S6qVZWjOdIbzTIxrcTg7o/edit#gid=0)  
* [**University of Houston Library's Bayou City DAMS**](https://digital.lib.uh.edu/):
    * [BCDAMS Metadata Application Profile](https://uhlibraries-digital.github.io/bcdams-map/)
    * [Metadata Dictionary](https://digital.lib.uh.edu/about/metadata)  
* [**UC San Diego Library**](https://library.ucsd.edu/dc):
    * [DAMS OWL Ontology](https://github.com/ucsdlib/dams/tree/master/ontology) 
* [**DPLA (Digital Public Library of America)**](https://dp.la/):
    * [MAP v.5.0](https://drive.google.com/file/d/1fJEWhnYy5Ch7_ef_-V48-FAViA72OieG/view): built on the foundations of the Europeana Data Model (EDM)
* [**reliures.bnf.fr**](http://reliures.bnf.fr/) (Bibliothèque Nationale de France) - Database converted in a Semantic Web framework gathering a selection (200) of French **digitised bookbindings**:
    * [Modèle de données RDF](http://reliures.bnf.fr/websemantique)
* [**data.bnf.fr**](https://data.bnf.fr/) (Bibliothèque Nationale de France) - Online platform where data coming from different databases (Gallica digital library, BnF general catalogue and BnF Archives & Manuscripts) is re-modelled in RDF (not replacing the existing catalogues but simply providing a “glue” between them): this application basically generates web pages providing standardized information, references and links about authors, works or subjects:
    * [BnF ontology bnf-onto](https://data.bnf.fr/ontology/bnf-onto/)
    * [bnf.fr Open Data](https://data.bnf.fr/en/opendata)
* [**BNB Linked Data Platform**](https://bnb.data.bl.uk/) (British Library) - A subset of the full British National Bibliography. It includes published books (including monographs published over time), serial publications and new and forthcoming books, representing approximately 3.9 million records:   
     * [Mapping MARC21 to RDF/XML](http://www.bl.uk/bibliographic/pdfs/mappingmarc2basicrdf.pdf)
     * [British Library Data Model - Book](http://www.bl.uk/bibliographic/pdfs/bldatamodelbook.pdf9)
     * [British Library data Model - Serial](http://www.bl.uk/bibliographic/pdfs/bldatamodelserial.pdf)    
* [**ASCH - _Developing interoperable metadata standards for contextualising heterogeneous objects, exemplified by objects of the provenance von Asch_**](https://www.sub.uni-goettingen.de/en/projects-research/project-details/projekt/asch/) (a project funded by the DFG (German Research Foundation), running from 1 September 2014 to 28 February 2018) - The aim of the project is the creation of an application profile for the provenance description of collection items and the development of a generic metadata framework supporting the merging of resource descriptions of different schemes:
     * [ASCH Application Profiles](http://asch.wiki.gwdg.de/index.php/ASCH_Model) --> see eg. the use of ido:hasDigitalRepresentation to relate the resource to its digital representation. 
     * [Best Practice Guide for Application Profiles and Ontologies](http://asch.wiki.gwdg.de/images/3/39/BPG_v6.pdf)   
 
<br />
              
### User guidelines   
      
* [**Phaidra Unipd**](https://phaidra.cab.unipd.it/):
     * [Help page](https://phaidra.cab.unipd.it/help_long)
     * [Printable guide (in italian): "Guida all'archiviazione"](https://phaidra.cab.unipd.it/static/guida-all-archiviazione.pdf)
* [**UNT Digital Library**](https://digital.library.unt.edu/) (University of North Texas):  
     * [Quick-Start Metadata Guide](https://library.unt.edu/digital-projects-unit/metadata/quick-start-guide/)    
     * [Metadata Input Guidelines](https://library.unt.edu/digital-projects-unit/metadata/input-guidelines-descriptive/#metadata-input-guidelines)
     * [Creating Metadata: template forms](https://library.unt.edu/digital-projects-unit/partners/creating-metadata/)     
* [**University of Houston Library's Bayou City DAMS**](https://digital.lib.uh.edu/):
     * [Metadata Input Guidelines](https://vocab.lib.uh.edu/bcdams-map/guidelines)
     * [Metadata Dictionary](https://digital.lib.uh.edu/about/metadata) 
* [**Mountain West Digital Library**](https://mwdl.org/index.php):
     * [General Guidelines for Digital Metadata](https://mwdl.org/getinvolved/guidelines.php)
* [**Deep Blue Data**](https://deepblue.lib.umich.edu/data) (University of Michigan) - Repository offered by the University of Michigan Library that provides access and preservation services for **digital research data** that were developed or used in the support of research activities at U-M: 
     * [Guide to Creating Metadata for Your Dataset in Deep Blue Data](https://deepblue.lib.umich.edu/data/metadata-guidance)
     * [Help page](https://deepblue.lib.umich.edu/data/help?locale=en) 
* [**Connecticut Digital Archive**](https://ctdigitalarchive.org/):
     * [CTDA Implementation Guidelines for MODS Records](https://confluence.uits.uconn.edu/confluence/display/CTDA/Describing+Your+Objects?preview=/50922349/73859578/CTDA_Metadata_Guidelines_201605.pdf)
* [**OAK Trust**](http://oaktrust.library.tamu.edu/) (Texas A&M University) - Open access digital repository for collecting, preserving, and distributing the scholarly output of the Texas A&M University and its partners: 
     * [Submitting Items to OAKTrust](https://library.tamu.edu/services/scholarly_communication/deposit/submitting.html)

<br />

### [Samvera Metadata Interest Group](https://wiki.duraspace.org/display/samvera/Samvera+Metadata+Interest+Group):
The scope of this group concentrates primarily on metadata as it relates to Samvera projects such as Hyrax, Avalon, Hyku, and migration to Fedora 4. Types of metadata for which the group has or intends to create recommendations include technical, structural, descriptive, and rights metadata.

<br />


## Vocabularies  
  
### Where to find controlled vocabularies/thesauri     
     
* [**LOV (Linked Open Vocabularies)**](https://lov.linkeddata.es/dataset/lov/vocabs) - The vocabulary collection is maintained by the LOV team of curators in charge of validating and inserting vocabularies in the LOV data base and assigning them a detailed review (updated on a yearly basis).
* [**BARTOC**](https://bartoc.org/) - A database of Knowledge Organization Systems and KOS related Registries, developed by the Basel University Library, Switzerland. BARTOC includes any kind of KOS from any subject area, in any language, any publication format, and any form of accessibility.    
* [**BARTOC Skosmos Browser**](https://bartoc-skosmos.unibas.ch/en/) - It provides access to SKOS concepts & vocabularies via BARTOC's SPARQL endpoint.
* [**Open Metadata Registry**](http://metadataregistry.org/vocabulary/list.html) - It provides services to developers and consumers of controlled vocabularies and is one of the first production deployments of the RDF-based Semantic Web Community's SKOS.  
* [**CESSDA Vocabulary Service**](https://vocabularies.cessda.eu/) - The service is provided by the Consortium of European Social Science Data Archives (CESSDA).  
* For a longer list, look into Appendix B of [NISO (2017). Issues in vocabulary management: A
technical report of the National Information Standards Organization, NISO TR-06-2017.](https://groups.niso.org/apps/group_public/download.php/18410/NISO_TR-06-2017_Iss%E2%80%A6) 

<br />
           
### Criteria for selecting vocabularies for reuse or defining new terms    
    
* [Selecting vocabularies](http://linkeddatabook.com/editions/1.0/#htoc54)   
* [Defining terms](http://linkeddatabook.com/editions/1.0/#htoc55)  

<br />
            
### RDA Value Vocabularies
* [**RDA Value Vocabularies**](http://www.rdaregistry.info/termList/)  

<br />
       
### PBCore Controlled Vocabularies
* [**PBCore Controlled Vocabularies**](http://pbcore.org/pbcore-controlled-vocabularies)  

<br />

### Local controlled vocabularies in digital repositories 
  
#### Local vocabulary managers   

* [**Cedar**](https://vocab.lib.uh.edu/en.html) - Vocabulary manager based on **iQvoc** and used by **University of Houston (USA)**.
   * On the structure of Cedar, see this article: [Andrew Weidner, Anne M. Washington & Xiping Liu (2019) Planting Cedar: An Open Source Linked Data Vocabulary Manager at the University of Houston Libraries, Journal of Library Metadata, 19:1-2, 53-68](https://doi.org/10.1080/19386389.2019.1589696)
* [**GESIS**](http://lod.gesis.org/thesoz/en.html) - Vocabulary manager, based on **iQvoc** and maintained by **GESIS Leibniz Institute for the Social Sciences**, which provides thesauri and classifications with a focus on indexing and research in the social sciences.
* [**UMTHES**](https://sns.uba.de/umthes/de.html) - Based on **iQvoc**, this thesaurus of the German Federal Environmental Agency (UBA) contains around 14,000 interlinked subject-specific and everyday language keywords. The join represents a structure in which a distinction is made between the more general headings and the more precise sub-terms (for example, tree <> conifer), but also terms related to one another are related (waste <> waste law). In addition, there are now 31,000 meaningfully set German words (synonyms) and 35,000 synonymous English terms (as of June 2017).    
* [**OpaqueNamespace**](http://opaquenamespace.org/vocabularies) - Linked data service based on **Controlled Vocabulary Manager**, an application originally developed for use in [**Oregon Digital**](https://www.oregondigital.org/catalog/).
* [**AGROVOC**](http://aims.fao.org/standards/agrovoc/functionalities/search) - Multilingual thesaurus, based on **SKOSMOS**, covering all areas of interest of the **Food and Agriculture Organization (FAO)** of the United Nations.
* [**Finto**](http://finto.fi/en/) - Finnish service for the publication and utilization of vocabularies, ontologies and classifications. It is based on **SKOSMOS**. 
* [**ACDH Vocabularies**](https://vocabs.acdh.oeaw.ac.at/en/) - Vocabulary repository service, based on **SKOSMOS** and developed by **ACDH-ÖAW** (Austrian Centre for Digital Humanities - Austrian Academy of Sciences), that allows for collaborative maintenance and publication of vocabularies and taxonomies of any kind.  
* [**STW Thesaurus for Economics**](http://zbw.eu/stw/version/latest/about.en.html) - World's most comprehensive bilingual thesaurus (almost 6,000 standardized subject headings and about 20,000 additional entry terms) for representing and searching for economics-related content. It has been developed by three institutions. 
* [**Heritage Data Vocabularies**](https://heritagedata.org/live/schemes.php) - National cultural heritage thesauri and vocabularies made available online as Semantic Web resources by the AHRC funded **SENESCHAL project**.
* **LifeWatch    Italy    thesauri** (see [here](http://www.servicecentrelifewatch.eu/documents/28189/0/LifeWatch-ITA+Thesauri+Documentation.pdf/27abb914-c055-4538-8eb0-069a0a0730bd) the documentation)- Currently 5 vocabularies based on **TemaTres**: [Aquatic Organisms Thesaurus](http://thesauri.lifewatchitaly.eu/AquaticOrganisms/index.php), [Phytoplankton Traits Thesaurus](http://thesauri.lifewatchitaly.eu/PhytoTraits/index.php), [Fish Traits Thesaurus](http://thesauri.lifewatchitaly.eu/fishTraits/index.php), [Zooplankton Traits Thesaurus](http://thesauri.lifewatchitaly.eu/zooplanktonTraits/index.php), [Alien Species Thesaurus](http://thesauri.lifewatchitaly.eu/AlienSpecies/).
* [**CESSDA Vocabularies**](https://vocabularies.cessda.eu/) - CESSDA Vocabulary Service enables users to discover, browse, and download controlled vocabularies in a variety of languages. The majority of the source (English) vocabularies included in the service have been created by the [DDI Alliance](https://www.ddialliance.org/). The Data Documentation Initiative (DDI) is an international standard for describing data produced by surveys and other observational methods in the social, behavioural, economic, and health sciences.
         
#### Local controlled vocabularies

* [**Oregon Digital controlled vocabularies**](https://oregondigital.org/controlled_vocabularies) - Controlled vocabularies configured in **Oregon Digital**. 
* [**UNT Vocabularies**](https://digital2.library.unt.edu/vocabularies/) - Controlled Vocabularies used by the **University of North Texas** Libraries digital infrastructure which includes: The UNT Digital Library, The Portal to Texas History, and the Gateway to Oklahoma History. 
* [**Vocabularies of the Bibliothèque nationale de France**](https://data.bnf.fr/en/en/vocabulary/) - Vocabularies used at the **Bibliothèque Nationale de France**.  
* [**ACDH Vocabularies**](https://vocabs.acdh.oeaw.ac.at/en/) - see for example [Iron-Age-Danube Thesaurus](https://vocabs.acdh.oeaw.ac.at/iad_thesaurus/en/), [travel!digital Thesaurus](https://vocabs.acdh.oeaw.ac.at/traveldigital_thesaurus/en/), [ARCHE Resource Type Category](https://vocabs.acdh.oeaw.ac.at/arche_category/en/)
* [**ELSST Thesaurus**](https://thesauri.cessda.eu/elsst/en/index/D) - The European Language Social Science Thesaurus (ELSST) is a broad-based, multilingual thesaurus for the social sciences. It is owned and published by the Consortium of European Social Science Data Archives (CESSDA) and its national Service Providers. The thesaurus consists of over 3,000 concepts and covers the core social science disciplines: politics, sociology, economics, education, law, crime, demography, health, employment, information and communication technology and, increasingly, environmental science.

<br />
        
### [List wiki SKOS Datasets](https://www.w3.org/2001/sw/wiki/SKOS/Datasets)


<br />

## Ontologies  
  
* [**CPOV (Core Public Organization Vocabulary)**](https://joinup.ec.europa.eu/solution/core-public-organisation-vocabulary/releases) - Data model for describing public organisations in the European Union.
             
* [**Performed Music Ontology**](http://performedmusicontology.org/) - An extension of the BIBFRAME ontology for describing performed music, both for mainstream and archival performed music collections. The ontology also includes six associated specialized vocabularies:• Audio Carrier vocabulary • Disc Cutting vocabulary • Encoding Format vocabulary • Medium Part Type vocabulary • Playing speed vocabulary • Tonal Center Vocabulary
                     
* [**Art and Rare Materials (ARM) BIBFRAME Ontology Extensions**](https://ld4p.github.io/arm/) - BIBFRAME extension ontologies (released in 2018) for modeling bibliographic metadata in the art and rare materials domains. These extensions include a core module and three modularized ontologies, i.e. awards, custodial history, and measurements. To address specific descriptive concerns, the group has also released a set of controlled vocabularies for arrangement of physical objects (e.g., rolled and unrolled), origin (e.g., of titles), status (e.g., of identifiers), typefaces, and handwriting types.



<br />

## Digital repositories registries

* [**DuraSpace Registry**](https://duraspace.org/registry/)
* [**ROAR**](http://roar.eprints.org/)
* [**re3data.org**](https://www.re3data.org/)
* [**OpenDOAR**](http://v2.sherpa.ac.uk/opendoar/)