## Phaidra Vocabulary Service - Modelling choices

This document will work as a supporting (in progress) documentation regarding modelling decisions and approaches carried out while structuring and representing Phaidra controlled vocabularies.

* [Concept scheme and collections](#concept-scheme-and-collections)        
* [Top concepts](#top-concepts)      
* [Semantic relations](#semantic-relations)
* [Documentary notes](#documentary-notes)


<br />
  
## Concept scheme and collections     
     
When arranging a large vocabulary, several levels exist for structuring its hierarchy: ‘facets’, ‘subfacets’ and ‘node labels’ are the technical terms which label them. Facets can be considered the major divisions of a controlled vocabulary, directly descending from the highest level of the hierarchical structure (‘root’) and grouping together concepts that share similar characteristics. Each facet may then have additional subdivisions, called ‘subfacets’. Finally, node labels or guide terms, which are usually represented by angled brackets (e.g. the term _< photographs by technique >_ in the _AAT Objects Facet_), provide a further possibility to logically distinguish groups of sibling concepts sharing a common parent concept (Harpring, 2010, pp.142-144). Overall, the existance of these concept groups in structured KOS is most often meant to support the cataloguing of resources and provide useful features for navigating a conceptual network (Baker, et al., 2016, p.16).       
               
In the context of Phaidra Vocabulary Server, display-related considerations were taken into account when choosing how to logically and consistently divide the terminology forming the whole vocabulary. Specifically, these considerations motivated the need of distinguishing homogeneous classes of concepts, referring, for example, to categories of objects (_Object type_) or movie genres (_< genre by motion pictures >_). Once carried out this modelling, decisions about the SKOS-encoding needed to be carried out.            
                      
Although the SKOS format was conceived to support the migration of different types of KOS in RDF language while reflecting best thesaurus construction principles, an exact compatibility with ISO 25964 (the latest standard on thesauri) misses. As officially stated, “[f]ully representing all of the information represented in a systematic display of a thesaurus or other knowledge organization system, including details of layout and presentation, is beyond the scope of SKOS” (W3C, SKOS Reference). However, some guidelines are provided.          
                         
The most relevant elements defined by SKOS standard in this context are _<skos:Concept>_, _<skos:ConceptScheme>_ and _<skos:Collection>_. A <skos:ConceptScheme> represents “the notion of an individual thesaurus, classification scheme, subject heading system or other knowledge organization system” (W3C, SKOS Reference) comprising a set of concepts (<skos:Concept>) which can be further grouped into collections (W3C, SKOS Reference). According to SKOS data model, a <skos:Collection> is a group of concepts that “share something in common”, conveniently grouped “under a common label” (W3C, SKOS Reference). Additionally, collections may be nested, which means that a collection may be part of another collection.                       
                            
Regarding arrays and node labels, SKOS documentation explicitly highlights that modelling them as instances of <skos:Collection>, instead of expressing them as mere concepts, is the best practice towards “semantic accuracy” (W3C, SKOS Primer). As stated, “there is a consensus that a node label does not represent a label for a concept in its own right” (W3C, SKOS Primer). Indeed, supposing to structure a microthesaurus related to the genre of the resources, if we model the concepts using normal semantic relationships the concept ‘genre’ would be considered a broader term of all the terms currently within the ‘genre’ vocabulary, e.g. ‘genre’ would be parent of ‘comedy’, which is not the case.
However, while pointing out this best practice, SKOS guidelines do not specify whether (and when) microthesauri and narrower subdivisions which structured KOS usually feature should be preferrably represented either as <skos:ConceptScheme> or  <skos:Collection>. Worldwide, divergent ad-hoc solutions have been opted by data modelers encoding non-flat vocabularies.                 
                                  
Facing the issue outlined above, the subsets of concepts arranged in Phaidra Vocabulary Service were encoded as <skos:Collection> according to the proposed correspondence between the ISO 25964 semantics and SKOS data model (NISO, 2013). In this document both thesaurus arrays (<iso-thes:ThesaurusArray>) and concept groups (<iso-thes:ConceptGroup>) are formally defined as subclasses of <skos:Collection>. 
Nevertheless, as argued by Alexiev and Cobb (2017), some limitations still occur due to additional constructs not covered by the SKOS standard, for example the fact that “you can’t say explicitly which are Top Collections in a scheme”. Albeit in the Getty Vocabulary Program (GVP) ontology this constraint was ontologically coped with defining an additional class (Alexiev and Cobb, 2017), in our case study the implementation of nested collections was assessed as the most straightforward solution.                   
                                   
<br />
  
## Top concepts     
     
SKOS provides a means (i.e. the property <skos:hasTopConcept>) to highlight which concepts are “topmost in the hierarchical relations for that scheme” (W3C, SKOS Reference), thus assuring an efficient access to the entry points in the hierarchy (W3C, SKOS Primer). There are “no integrity conditions enforcing this convention”, though (W3C, SKOS Reference).              
                            
In our case, the real navigation-enablers and entry points are represented by the facets, encoded in SKOS as collections. Although <skos:hasTopConcept> refer to concepts, not to collections, using this property within this context would be not only quite useless but also tricky, because it would display a “false” vocabulary structure. We thus decided to omit <skos:HasTopConcept>, adhering to the similar choice made in the Getty Vocabulary Program (GVP) ontology.            
                       
<br />     
                  
## Semantic relations    
                  
In SKOS data model concepts can be linked by hierarchical and associative semantic relations. The former category consists of two types of relations, <skos:broader> and <skos:narrower>, which define if a concept is more general or specific than the other. The latter category, <skos:associative>, allows to assert a non-hierarchical link, meaning that a concept is ‘related’ to another but it is not broader than it.    
                    
The properties <skos:broader> and <skos:narrower> are asymmetric (W3C, SKOS Primer), so that whenever one direction of the relation is stated, e.g. <skos:broader>, there’s no need to explicit <skos:narrower> in the encoding of the related concept because it can be easily inferred by reasoners. 
Equally, <skos:related> is a symmetric property (W3C, SKOS Reference), which entails that if A is <skos:related> to B, then B is <skos:related> to A.                
                         
According to these conditions, in Phaidra Vocabulary Service it was thus decided to limit the information and encode just the one needed.         
              
<br />
         
## Documentary notes
               
From a human perspective, documentation, such as scope notes and definitions, is helpful to define and make clear the meaning of concepts. Among the seven SKOS properties offered for this purpose, <skos:scopeNote> and <skos:definition> should specifically be used for providing information about the meaning of a concept. Whereas <skos:scopeNote> “supplies some, possibly partial, information about the intended meaning of a concept, especially as an indication of how the use of a concept is limited in indexing practice” (W3C, SKOS Primer), <skos:definition> “supplies a complete explanation of the intended meaning of a concept” (W3C, SKOS Primer).     
                                
Considering this differentiation, <skos:definition> was preferred against <skos:scopeNote> to provide the intended meaning of each concept of Phaidra Vocabulary Service.              
                     
In quite all the cases, the meaning of the concepts of Phaidra local vocabularies come from external sources: it was decided to register separately this information using the property <skos:EditorialNote>, meant for KOS managers to  supply “information that is an aid to administrative housekeeping” (W3C, SKOS Primer).