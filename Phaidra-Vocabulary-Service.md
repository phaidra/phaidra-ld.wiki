## Phaidra Vocabulary Service - Modelling choices

This document (:exclamation: in progress :exclamation:) will work as a supporting documentation regarding modelling decisions and approaches carried out while structuring and representing Phaidra controlled vocabularies.

* [Concept scheme and collections](#concept-scheme-and-collections)        
* [Top concepts](#top-concepts)      
* [Semantic relations](#semantic-relations)
* [Documentary notes](#documentary-notes)              
* [References](#references)
* [Resources](#resources)

<br />
  
## Concept scheme and collections     
     
When arranging a large vocabulary, several levels exist for structuring its hierarchy: ‘facets’, ‘subfacets’ and ‘node labels’ are the technical terms which label them.     
Facets can be considered the major divisions of a controlled vocabulary, directly descending from the highest level of the hierarchical structure (‘root’) and grouping together concepts that share similar characteristics. Each facet may then have additional subdivisions, called ‘subfacets’. Finally, node labels or guide terms, which are usually represented by angled brackets (e.g. the term [\<photographs by technique\>](http://vocab.getty.edu/page/aat/300127011) in the _AAT Objects Facet_), provide a further possibility to logically distinguish groups of sibling concepts sharing a common parent concept [[1](#ref-1)]. Overall, the existance of these concept groups in structured KOS is most often meant to support the cataloguing of resources and provide useful features for navigating a conceptual network [[2](#ref-2)].       
               
In the context of Phaidra Vocabulary Server, display-related considerations were taken into account when choosing how to logically and consistently divide the terminology forming the whole vocabulary. Specifically, these considerations motivated the need of distinguishing homogeneous classes of concepts, referring, for example, to categories of objects ([Object type](https://vocab.phaidra.org/vocabulary/en/collections/NB34-DPJR.html)) or movie genres ([Genre for motion pictures](https://vocab.phaidra.org/vocabulary/en/collections/V4VX-G7QX.html)).     
Once carried out this modelling, decisions about the SKOS-encoding needed to be carried out.            
                      
Although the SKOS format was conceived to support the migration of different types of KOS in RDF language while reflecting best thesaurus construction principles, an exact compatibility with ISO 25964 (the latest standard on thesauri) misses. As officially stated, “[f]ully representing all of the information represented in a systematic display of a thesaurus or other knowledge organization system, including details of layout and presentation, is beyond the scope of SKOS” [[3](#ref-3)]. However, some guidelines are provided.          
                         
The most relevant elements defined by SKOS standard in this context are **<skos:Concept>**, **<skos:ConceptScheme>** and **<skos:Collection>**.    
A **<skos:ConceptScheme>** represents “the notion of an individual thesaurus, classification scheme, subject heading system or other knowledge organization system” [[3](#ref-3)] comprising a set of concepts (**<skos:Concept>**) which can be further grouped into collections [[3](#ref-3)]. According to SKOS data model, a **<skos:Collection>** is a group of concepts that “share something in common”, conveniently grouped “under a common label” [[3](#ref-3)]. Additionally, collections may be nested, which means that a collection may be part of another collection.                       
                            
Regarding arrays and node labels, SKOS documentation explicitly highlights that modelling them as instances of **<skos:Collection>**, instead of expressing them as mere concepts (i.e. **<skos:Concept>**), is the best practice towards “semantic accuracy” [[4](#ref-4)]. As stated, “there is a consensus that a node label does not represent a label for a concept in its own right” [[4](#ref-4)]. Indeed, suppose to structure a microthesaurus related to the genre of the resources: if we model concepts using normal semantic relationships, the concept ‘genre’ would be considered a broader term of all the terms currently within the ‘genre’ vocabulary, e.g. ‘genre’ would be parent of ‘comedy’, which is not the case.           
However, while pointing out this best practice, SKOS guidelines do not specify whether (and when) microthesauri and narrower subdivisions should be preferrably represented either as **<skos:ConceptScheme>** or  **<skos:Collection>**. Worldwide, divergent ad-hoc solutions have been opted by data modelers encoding non-flat vocabularies.                 
                                  
Facing this issue, the subsets of concepts arranged in Phaidra Vocabulary Service were encoded as **<skos:Collection>** according to the proposed correspondence between the ISO 25964 semantics and SKOS data model [[5](#ref-5)]. In this document both thesaurus arrays (**<iso-thes:ThesaurusArray>**) and concept groups (**<iso-thes:ConceptGroup>**) are formally defined as subclasses of **<skos:Collection>**.           
Nevertheless, as argued by Alexiev and Cobb [[6](#ref-6)], some limitations still occur due to additional constructs not covered by the SKOS standard, for example the fact that “you can’t say explicitly which are Top Collections in a scheme”. Albeit in the [Getty Vocabulary Program (GVP) ontology](http://vocab.getty.edu/ontology) this constraint was ontologically coped with defining an additional class [[6](#ref-6)], in Phaidra framework the implementation of nested collections was assessed as the most straightforward solution.                   
                                   
<br />
  
## Top concepts     
     
SKOS provides a means (i.e. **<skos:hasTopConcept>**) to highlight which concepts are “topmost in the hierarchical relations for that scheme” [[3](#ref-3)], thus assuring an efficient access to the entry points in the hierarchy [[4](#ref-4)]. There are “no integrity conditions enforcing this convention”, though [[3](#ref-3)].
                            
In our case, the real navigation-enablers and entry points are represented by the facets, encoded in SKOS as **<skos:Collection>**. First, **<skos:hasTopConcept>** should refer to concepts, not to collections. Secondly, the use of this property within this context would be not only quite useless but also tricky, because it would display a “false” vocabulary structure. We thus decided to omit **<skos:HasTopConcept>**, adhering to the similar choice made in the Getty Vocabulary Program (GVP) ontology [[6](#ref-6)].
                       
<br />     
                  
## Semantic relations    
                  
In SKOS data model concepts can be linked by hierarchical and associative semantic relations. The former category consists of two types of relations, **<skos:broader>** and **<skos:narrower>**, stating whether a concept is more general or specific than the other. The latter category, **<skos:associative>**, allows to assert a non-hierarchical link, meaning that a concept is ‘related’ to another but it is not broader than it.    
                    
The properties **<skos:broader>** and **<skos:narrower>** are each other's inverse [[4](#ref-4)]. So whenever one direction of the relation is stated, e.g. **<skos:broader>**, there’s no need to explicit **<skos:narrower>** in the encoding of the related concept because that can be easily inferred by reasoners.      
Equally, **<skos:related>** is a symmetric property [[3](#ref-3)], which entails that if A is **<skos:related>** to B, then B is **<skos:related>** to A.                
                         
According to these conditions, in Phaidra Vocabulary Service it was decided to limit the information and encode the data just needed.         
              
<br />
         
## Documentary notes
               
From a human perspective, documentation, such as scope notes and definitions, is helpful to define and make clear the meaning of concepts. Among the seven SKOS properties offered for this purpose, **<skos:scopeNote>** and **<skos:definition>** should specifically be used for providing information about the meaning of a concept. Whereas **<skos:scopeNote>** “supplies some, possibly partial, information about the intended meaning of a concept, especially as an indication of how the use of a concept is limited in indexing practice” [[4](#ref-4)], **<skos:definition>** “supplies a complete explanation of the intended meaning of a concept” [[4](#ref-4)].     
                                
Considering this differentiation, **<skos:definition>** was preferred against **<skos:scopeNote>** to provide the intended meaning of each concept of Phaidra controlled vocabularies.              
                     
In quite all the cases, the meaning of the concepts of Phaidra vocabularies comes from external sources: it was decided to register separately information about the source in **<skos:editorialNote>**, meant for KOS managers to  supply “information that is an aid to administrative housekeeping” [[4](#ref-4)].
             
<br />
         
## References       
              
<a id="ref-1"></a>[1] Harpring, P., 2010.  _Introduction  to  Controlled  Vocabularies. Terminology for Art, Architecture, and Other Cultural Works._ [online] Available at: <https://www.getty.edu/research/publications/electronic_publications/intro_controlled_vocab/>.                     
           
<a id="ref-2"></a>[2] Baker, T., Bechhofer, S., Isaac, A., Miles, A., Schreiber, G., and Summers, E., 2016. _Key Choices in the Design of Simple Knowledge Organization System (SKOS)._ [online pdf] Available at: <https://arxiv.org/pdf/1302.1224.pdf>.                     
                              
<a id="ref-3"></a>[3] World Wide Web Consortium (W3C), 2009b. _SKOS Simple Knowledge Organization System Reference._ W3C Recommendation. Available at: <https://www.w3.org/TR/skos-reference/>.           
                     
<a id="ref-4"></a>[4] World Wide Web Consortium (W3C), 2009a. _SKOS Simple Knowledge Organization System Primer._ Working Group Note. Available at: <https://www.w3.org/TR/skos-primer/>.               
                             
<a id="ref-5"></a>[5] NISO, 2013. _Correspondence between ISO 25964 and SKOS/SKOS XL Models._ [online pdf] Available at: <https://groups.niso.org/apps/group_public/download.php/12351/Correspondence%20ISO25964-SKOSXL-MADS-2013-12-11.pdf>.                 
                          
<a id="ref-6"></a>[6] Alexiev, V., and Cobb. J., 2017. _Getty Vocabularies: Linked Open Data - Semantic Representation._ Version 3.4. [HTML version] Available at: <http://vocab.getty.edu/doc>.
             
<br />
         
## Resources

- [iQvoc editorial team tutorial](http://iqvoc.net/EditorialTeamTutorial.pdf)
- [NISO (2017). Issues in vocabulary management: A
technical report of the National Information Standards Organization, NISO TR-06-2017.](https://groups.niso.org/apps/group_public/download.php/18410/NISO_TR-06-2017_Iss%E2%80%A6)     
              