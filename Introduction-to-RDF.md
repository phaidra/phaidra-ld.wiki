[1. Contextual framework: what do we mean by _Web of Data_?](#contextual-framework-what-do-we-mean-by-web-of-data)           
  * [Core of the _Web of Data_](#core-of-the-web-of-data)       
  * [How to create a _Web of Data_: the _Linked Data_ principles](#how-to-create-a-web-of-data-the-linked-data-principles)        

[2. Data representation: RDF](#data-representation-rdf)               
  * [RDF components](#rdf-components)                   
  * [Modelling RDF](#modelling-rdf)                 
  * [Types of RDF data](#types-of-rdf-data)            
  * [RDF serializations](#rdf-serializations)
    
[3. Data representation: Ontologies and vocabularies](#data-representation-ontologies-and-vocabularies)        
  * [_Semi-formal_ and _formal_ ontologies](#semi-formal-and-formal-ontologies)                  
  * [Standard for representing a vocabulary: SKOS](#standard-for-representing-a-vocabulary-skos)             
  * [Standards for representing an ontology: RDF-S and OWL](#standards-for-representing-an-ontology-rdf-s-and-owl)               
  * [Linked Open Vocabularies](#linked-open-vocabularies)                  
                       

[4. JSON-LD syntax: examples from Phaidra data model](#json-ld-syntax-examples-from-phaidra-data-model)     
      
[5. References](#references)   
    
[6. Interesting resources](#interesting-resources)


## Contextual framework: what do we mean by _Web of Data_?        
      
### Core of the _Web of Data_:  
   
          
**1)** **Associations** between every bit of information, and not between documents:

![WebOfData](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/From-a-Web-of-Documents-to-a-Web-of-Data.png)    
Source image: [1]

Tim Berners Lee developed the idea of the Semantic Web as a machine-readable network of information, a truly navigable web of knowledge crafted for computers: a 'comprehensive, open infrastructure for publishing information and building connections between real things in the world' [2] (actually, this was his idea for the World Wide Web from the very beginning: see this talk by James Hendler at SWIB18 Conference https://www.youtube.com/watch?v=FchE3ktj7U0&feature=youtu.be).
Here the term 'association' refers to both relationships manually encoded in RDF and relationships automatically inferred by software agents.             
              
►    Outcomes: powerful data sharing and integration.            
                         
<br />

**2)**  Render data **understandable** by computers (and not only by humans) so that automatic agents can access, interpret and aggregate data:

I.e. **add semantics, meaning,** thus knowledge to data [2]: express explicitly the meaning and context of data by giving their formal definition.    
With provided context, for example, a search engine would be able to recognise whether web pages are talking about the jaguar as the animal or the jaguar as the car.

![wordJaguar](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/wordJaguar.png)    
Source image: [3]          
                                  
                        
This means render explicit the process through which people acquire knowledge and tend to think: what is the object I am talking about and how it relates with other resources.      
             
►   Outcomes: efficient communication and much more meaningful information discovery.              
<br />                                                  
                                             
**3)** Make computers gain associative memory like humans and be able to **automatically reason over linked knowledge** [2]: what is called _logical deduction_.   
    
At the basis of Semantic Web there is the assumption that computers can access both a structured set of information and a set of inference rules (which are made possible by ontologies) through which they can automatically reason.        
           
►   Outcome: alternate, even serendipitous, forms of resource and information discovery [2].

<br /> 

* ### How to create a _Web of Data_: the _Linked Data_ principles
      

1) Use URIs as names for things

2) Use HTTP URIs so that people can look up those names → if someone clicks on an URI in a Web browser, the browser would retrieve some information about the thing represented by the identifier 

3) When someone looks up a URI, provide useful information, using the standards (RDF, SPARQL) → provide data with meaning and context

4) Include links to other URIs. so that they can discover more things      
                         
                                              
This is what is referred to as **Linked Data (LD)** [4]: the use of a set of technologies and standards to create machine-readable interconnected collections of data from diverse domains   
                                                            
 <br />                                        
                                                 
                                                                  
## Data representation: RDF   
      
* ### RDF components    
     
The means by which the Semantic Web associate data is **RDF (Resource Description Framework)**, an abstract model and format to describe the **relationships** among information [5].    
Being a language for representing information about resources in the Web, it can be used to create a machine-interpretable description about any data, including documents, people, physical objects, and abstract concepts.      
     
RDF is based on the _predicate logic_ (also called _first-order logic_): according to this logic, **information is expressible** with assertions called _statements_, where each statement expresses something about a resource.   
    
Each statement takes the form of a triple made of three elements:   
* _subject_ =  the thing you are describing   
* _predicate_ =  the property, attribute or relationship you are attributing to that thing in order to describe it   
* _object_ = the value of that property.  

  ![RDFstatement](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/RDFstatement.jpg)               
   Source image: [6]                 
                             
<br />
   
RDF's ability of associating data lies on the fact that the subject of a triple could be at the same time in the object position of another triple: RDF is then able to interlink the two triples.

  ![VermeerExample_RDF](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/VermeerExample_RDF.jpg)
                       
RDF thus simply expresses some assertions on the world, i.e. unambiguous information stating relationships among objects, resources, persons, real world facts, which are processable by computers, too.      
    
  <br />      

* ### Modelling RDF   
      
Each RDF statement (subject-predicate-object) can be **modelled** in two ways, without changing its meaning or its truth value [2].   
    
Suppose we have a digital representation of an Ancient Greek pot and we want to state that this object is an image.
We can model this statement as:   
1. a **triple**, which looks like a sentence:   

  ![greekpot_sentence](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/greek%20pot_sentence.jpg)
    
2. a **graph segment** consisting of two _nodes_ with a directed _edge_ between them.   
In the graph version, the start node is the subject, the target node is the object, and the edge is the predicate pointing from the subject to the object. Thus every RDF statement is a statement regarding some relationship a subject has to an object.       
    
  ![greekpot_graph](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/greek%20pot_graph.jpg) 
       
  <br />
 
* ### Types of RDF data   
    
An RDF statement is intended to be consumed by software. In other words, it is written in such a way that a computer can **unambiguously identify** each of its components so that it can relate them to other statements [2]. According to this, each component should consist of **unique identifiers (IRIs)**, which both uniquely identify a thing and provide a pointer to it (as in the above example).   
     
However, **an object does not have to be an IRI**, and this is the only exception to RDF’s IRI requirement. An object can be also a data value (_literal value_) such as a number, a date, a string, or some other data type [2][5].    
So, the previous example could be extended with other RDF objects as in the following picture: 
     
  ![typesOfRDFdata](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/typesOfRDFdata.jpg) 
     
  <br />      

* ### RDF serializations    
     
In its turn RDF can be serialized in different formats, i.e. it can be expressed using different syntaxes.     
The main serializations are [2][7]:    
* **RDF/XML**: it is the standard interchange format for Semantic Web data. It is very difficult to read.    
* **Turtle** (Terse RDF Triple Language): it is well suited for human comprehension (easy to read). It can almost seem at times like English language sentences.     
* **Notation 3**, or N3: similar to Turtle.     
* **JSON-LD**: JSON syntax for RDF data. → It is the one which will be used in Phaidra platform    
* **RDFa**: format for embedding triples into HTML. It defines a handful of HTML attributes that can be used with existing HTML markup elements to encode RDF into various contexts such as Web or XML pages.    
     
   <br /> 
        
## Data representation: Ontologies and vocabularies  
      
RDF (and RDF serializations) cannot be understood without taking in consideration the nature and the role of ontologies.
As mentioned in the contextual introduction of this page, each term and relationship needs a formal definition in order to be understood by computers. Indeed, RDF would require that you are able to **relate any subject, predicate or object URI to a vocabulary**, such as a taxonomy or ontology: a vocabulary identifies what the URI is, describing the basic concept the term refers to [2]. 
RDF has its own vocabulary (ex. rdf:property, rdf:type, etc), which is usually extended using other vocabularies in order to describe objects and their properties. We will list the main Linked Open Vocabularies in a moment, but first we will explain what an ontology is and how it relates to a _vocabulary_.     
<br />
* ### _Semi-formal_ and _formal_ ontologies     
     
Ontologies / vocabularies can be considered the key enablers for the Semantic Web since:     
* they provide **context**, i.e. a machine readable description of concepts, terms, and relationships within a knowledge domain.    
* they are the sources for providing resources of a shared **meaning** in a given domain of knowledge: meaning, in terms of human knowledge, consists on what a thing is and which are its relationships with the other things in that portion of world.    
        
Per se, the term _ontology_ refers to an ontology in its simple form, such as a taxonomy, controlled vocabulary, thesaurus, as well as to an ontology in its formal and much more complex structure. However, there are some differences:    
                               
  ![vocabulariesVsontology](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/vocabulariesVsontologies.jpg)       
   Source image: [8]                                         
<br />
* Taxonomies, thesauri or controlled vocabularies (ex. COAR Resource Type Vocabulary) are structured collections of terms used to describe a field of interest or area of concern. Each term has its definition and terms are in **hierarchical** (parent-child) or **associative** relationship to other terms.                                     
                                                  
  ↓      
These can be classified as **_semi-formal_ ontologies**. A thesaurus or classification scheme does not have a formal semantics and it does not assert any fact or axiom on how a piece of world is structured. It only identifies and describes, in natural and informal language, a set of ideas or meanings called _concepts_ which can be organised in structures, i.e. hierarchies and associations.                    
 
 <br />                                                                                                        
                        
* Controlled vocabularies in their turn may be part of an ontology. Ontologies (in the strict sense) are more complex and more formal knowledge representations.                                                
                                                        
Suppose you are doing a research on the history of the Roman Empire and in order to focus on a specific aspect, you first need to explain how the Roman society was organised. You will describe the empire's territorial organisation and explain what a "province" was in Ancient Rome, you will detail the history of the Roman political structure and then focus on a specific temporal instance of the government, and so on. Partly, you could come up with a sort of conceptual map like this:     
<br />    
  ![ancientRome_government](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/AncientRome_government.jpg)     
   Source image: [9]    
                                                            
<br />        
                                    
In a philosophical sense (Aristotle firstly introduced the concept), the term _ontology_ exactly refers to an abstract model of the state of affairs of an certain area of interest, 'a particular system of categories accounting for a certain vision of the world' [10]. An ontology takes the objects, concepts and other relevant entities and it explicitly defines them and the relationships among them.                  
                                                        
Computer science community has adapted the word _ontology_ to the digital environment to describe an engineering artifact which can be defined as a '**formal, explicit specification of a shared conceptualisation**' [11] of a domain of interest. I.e. a formal specification of a conceptualization of a piece of our world that define in a machine-readable manner, through axioms and facts (thus in an ontology representation language):                  
                     • the concepts in a domain (_classes_)                                      
                     • concrete examples of these concepts (_instances_)                                
                     • the relationships between concepts (_properties_)                                  
                                              
Explaining the definition, _conceptualization_ refers to an abstract model of some phenomenon in the world by identifying the relevant concepts of that phenomenon. _Explicit_ means that the types of concepts used and the constraints on their use are explicitly defined. _Formal_ refers to the fact that an ontology is based on the Description Logic, i.e. a series of facts and axioms about the world. This enables computer to reason (and deduce) over information. _Shared_ reflects the notion that an ontology captures consensual knowledge, that is, it is not private to some individual, but accepted by a group [11].                                      
                                                   
 ↓      
These types of ontologies are classified as **_formal_ ontologies**, which are the ones which enable Semantic Web services to reason over data: they specify the logic characteristics and constraints of properties, the equivalence of terms, the cardinalities of associations, and on these features inference techniques can be applied.

 <br /> 

* ### Standard for representing a vocabulary: SKOS
                              
The most common format for representing semi-formal **Knowledge Organization Systems (_KOS_)** (controlled vocabularies, thesauri, taxonomies, etc) is **Simple Knowledge Organization System (SKOS)** data model [12][13]. This is defined as a data-sharing standard (in context of Semantic Web and Linked Data) recommended by the W3C community for representing existing systems used to organize information.         
                                
Based on the assumption that the Knowledge Organization Systems share a similar structure and content, SKOS allows them to be transformed from isolated entities of organized information into a global machine-readable network of highly integrated conceptual schemes, which are thus publishable in the Web, shareable, readable, wider re-usable and therefore automatically (and much more meaningfully) discoverable by software applications.                 
                                  
SKOS per se is not a formal language, although it may be used with one of them: it is an RDF vocabulary which enables concepts of a specific KOS to be explicitly defined and linked internally or externally (among multiple KOSs) through hierarchical or associative semantic relations.                                       
                                               
 <br /> 

* ### Standards for representing an ontology: RDF-S and OWL                      
                                
Ontologies require a specific language for their representation. Two standards exist:  
                                            
* **RDF-S (RDF Schema)**:
RDF-S is an extension of the RDF vocabulary with basic ontology elements: it is a language for describing basic types and relationships for Semantic Web vocabularies [2][14].                                   
The RDF Schema uses some primitives for specifying hierarchical relationship:                                 
    • a **class** is the means to specify what the concept in your domain is, e.g. an animal, a person, etc. It can be seen as a conceptual category. As an example, in FOAF, an ontology for describing people and people-related information, foaf:Person and foaf:Organization are two classes.                             
    • a **subClass** allows a refinement of the class in a hierarchical way, and each subClass inherits all the characteristics from its super Class. In FOAF ontology, both foaf:Person and foaf:Organization are sub-classes of foaf:Agent.                                   
    • a **property** is the means to define the relationships between concepts. The Property class is defined in RDF, so RDFS simply extends this notion with the **subPropertyOf** property, to enable properties to inherit characteristics from one another as classes can do.                       
                
                             
* **OWL (Web Ontology Language)**:                         
It is the specific language for modelling ontologies and their formal semantics in the Semantic Web. It extends the basic concepts of RDFS with more vocabulary: among others, cardinality (e.g. "exactly one"), equality, richer typing of properties, characteristics of properties (e.g. symmetry), and enumerated classes [3].                                   
                                              
   <br />                                

* ### Linked Open Vocabularies 
<br /> 

  ![LOV](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/LOV.jpg)      
   Source image: [15]

Some of the main Linked Open Vocabularies (LOV) (https://lov.linkeddata.es/dataset/lov/) used to describe data in RDF are:               
                               
* **Dublin Core Metadata Initiative** (**DCMI**) Terms:                     
a vocabulary for describing general metadata used in the Web                      
* **Friend of a Friend** (**FOAF**):                         
an ontology on people and related information                              
* **Simple Knowledge Organization System** (**SKOS**):                    
a vocabulary for representing concepts, words and their relationships                         
* **Schema.org**:                           
a vocabulary that contains the machine-readable definitions of the most commonly used concepts, with many classes related to bibliographic metadata                            
* **BIBFRAME** – **Bibliographic Framework Initiative**:                         
an ontology for describing library resources                               
* **The Bibliographic Ontology** (**BIBO**):                        
an ontology which describes bibliographic things                          
* **Europeana Data Model** (**EDM**):                   
a Semantic Web data model for cultural heritage information                                   
* **CIDOC Conceptual Reference Model** (**CIDOC CRM**):                       
a conceptual model which provides a formal structure for describing the implicit and explicit concepts and relationships used in cultural heritage documentation.                      
                      
  <br />                               

## JSON-LD syntax: examples from Phaidra data model             
                     
Learning what defining the nature of an object means, i.e. categorizing it as being of a specific class of an ontology, was a pivotal step for understanding the modelling in JSON-LD syntax which will be discussed here.

As we mentioned above, **JSON-LD** (which stands for _JavaScript Object Notation for Linked Data_) is one of the possible format to encode Linked Data and it is particularly intended to be used in Web-based programming environments.
We will go through Phaidra's RDF data model in order to explain JSON-LD syntax, but first some preliminary notions (which summarise what can be found here: [16][17][18][19]) are needed.            
                             
* The JSON-LD document should be read as a **hierarchical structure**. The root node, i.e. the subject of all the RDF statements, is our digital object: this is what we are describing. Predicates follow, with their correspondent objects.          
[Technically, RDF objects are simply called _nodes_ in JSON-LD grammar, since the term _object_ is used for referring to a JSON-specific data type]      
                         
<br /> 
    
  ![JSON-LD_structure](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/JSON-LD_structure.jpg)  
                         
<br /><br />
                           
* As we have seen, vocabularies/ontologies should be referenced in order to explain the meaning of data. When modelling our metadata elements in RDF data model, the **predicate** portion of a triple should thus come from a vocabulary/ontology, which lets computers "understand" the meaning of any of these terms. The namespace is the mechanism through which it is stated which vocabularies or ontologies define the properties (or classes, see following point) of the described resources: e.g. _dce:title_ refers to the property _title_ of the Dublin Core Metadata Elements Set vocabulary, whereas _bf:shelfMark_ refers to the property _shelfMark_ of the BIBFRAME vocabulary.                  

<br /> 
   
  ![predicate_dcetitle](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/predicate_dcetitle.jpg) 
                                    
<br />
                                    
* But predicates are not the only position where we can point to ontologies/vocabularies. In Linked Data it is important to clarify what the things we are modelling in RDF are. Indeed, the semantics of our resources could be inferred by the predicates associated with our nodes. However, making explicit, whenever possible, that we are referring to a specific class of an ontology would rather help data to be really machine-readable and machine-processable. According to JSON syntax, in the subject or object positions this can be done associating a ```@type``` keyword, which tells the application that you are talking about an instance of a specific class explicitly defined in an external ontology [17].      
Exemplifying, in the figure below we are typing our object as an instance of the class _Concept_ in SKOS vocabulary.
 
<br />

   ![object_@type](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/object_%40type.jpg)                                      

<br /> 
                                                                  
* In order to be linked and externally referenced, each node in a graph should have an identifier (an IRI), and in JSON-LD context this is accomplished by using the ```@id``` keyword. However, there are cases where we could not be able to uniquely identify a node: in linked data graphs these locally-created pieces of information without an identifier are called _blank nodes_. Whereas in RDF data model blank nodes should have their own _blank nodes identifiers_, JSON-LD syntax allows the use of blank nodes by simply omitting the ```@id``` keyword.    
In all our examples taken from JSON-LD serialization of Phaidra data model, all the nodes miss an ```@id```: they can thus be identified as _blank nodes_.

<br /><br />   

Now, assume we have digitised an old book about botany published in the 18th century and we are going to describe this digital object in our repository. The object of our RDF statements can be:                      
                                   
 1. a **string** (called _term_ in JSON-LD grammar):                  
                                        
We want to say that this book is written in latin. After selecting the property _language_ from DCMI Metadata Terms vocabulary as our predicate, we simply need the value of the language ("la") as the object of this statement.   
<br />     

  ![string_language](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/string_language.jpg)                   

<br /><br />
                                         
 2. an **URI** (also called _term_ in JSON-LD grammar):                   
                              
We want to define which license is applied to our digital object: in doing so, as the object of the property _rights_ coming from Europeana Data Model vocabulary, we want to use the unique URI of the Creative Commons license which we refer to.   
<br />

  ![URI_license](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/URI_license.jpg)                                        
  
<br /><br />
                                  
 3. a **value with its language** (called _value object_ in JSON-LD grammar):          
                             
The keyword ```@language``` allows what JSON-LD names _string internationalization_, i.e. to annotate a string with its language. This is particularly useful when you need to express the value of a property in multiple languages.    
You have probably already noticed that this is a case where we find the term _object_ as intended in JSON-LD syntax. A _JSON object_ is a structure 'represented as a pair of curly brackets surrounding zero or more members composed of name-value pairs' [16], where the name (or key) has always to be unique. Two key-value pairs would be for example:        
  ```"type" : "Person"```        
  ```"name" : "John"```
                 
Going back to our real-world example, we want to specify an additional rights statement referred to the digital object: we will write this string in German but we also want to duplicate this statement to give its translation into English. As you can see from the picture, we will have two _value objects_, each of which is contained in a pair of **curly** brackets. Both the value objects are then sorrounded by a pair of **square** brackets: these brackets need to be used in any case where there is an array of variables, in this example two objects. The **square** brackets represent a specific structure in JSON called _array_.     
<br />

  ![value+language_rights](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/value%2Blanguage_rights.jpg) 

<br /><br />              
                                        
 4. an **object** with its own properties (called _node object_ in JSON-LD grammar):           
                            
It may happen that the object of your statement needs more than a single predicate to be described. This is the case of complex objects that have multiple properties, e.g. a title, which could have sub-fields as a translated title and a subtitle, or a name, with its associated firstname, lastname, VIAF id, etc.                            
                                 
The _embedding_ is a JSON-LD feature that allows to use an object as value of another object, i.e. to create an object with is own predicates and link it to the subject of your statement. It can be seen as a **nesting**, since it creates a parent-child relationship between the two nodes.                                
In creating your object within another object you are modelling an object in its own right. As mentioned many times so far, it would be thus useful to make clear the computer what the thing in your domain is.                  
                                              
We will go through a visual example in order to understand how this nesting works. We are cataloguing our book and we want to add the main entry for it, i.e. the title "Plantarum Icones Hactenus Ineditæ / Fasciculus III" and its subtitle "Plerumque Ad Plantas In Herbario Linnæano Conservatas Delineatæ", which we want to register distinctly from the title but still as associated with it.       
Being a title a complex object, the modelling will be that of a _node object_. First, this would be the hierarchy if represented in a graph:                      
<br />

  ![nodeobject_hierarchy](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/node%20object_hierarchy.jpg)  

<br />                                          
                                       
Now, in JSON-LD syntax:   
<br /><br />
                              
  ![nodeobject_1](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/node%20object_1.jpg)

<br /><br />

  ![nodeobject_2](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/node%20object_2.jpg)

<br /><br />

  ![nodeobject_3](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/node%20object_3.jpg)

<br /><br />

  ![nodeobject_4](https://github.com/phaidra/phaidra-ld/blob/master/doc/img/node%20object_4.jpg)

<br />

                              

## References       
                 
1. Fidjeland, M. K., Reitan, B. K., Hansen, B. J., Halvorsen, J., Langsæter, T. and Hafnor, H., 2010. _From a Web of Documents to a Web of Data._ [image online] Available at: <https://www.researchgate.net/profile/Bjorn_Hansen6/publication/267989033/figure/fig4/AS:295466601336848@1447456135906/From-a-Web-of-Documents-to-a-Web-of-Data.png> [Accessed 14 December 2018]. License: https://creativecommons.org/licenses/by/4.0/.      
                           
2. Powell, J., and Hopkins, M., 2015. _A Librarian’s Guide to Graphs, Data and the Semantic Web_. Chandos Publishing.     
                    
3. Sikos, L. F., 2015. _Mastering structured data on the Semantic Web. From HTML5 Microdata to Linked Open Data_. APress.            
               
4. Berners-Lee, T., 2009. _Linked Data_. [web page] Available at: <https://www.w3.org/DesignIssues/LinkedData.html> [Accessed 14 December 2018].                 
                          
5. World Wide Web Consortium, 2014. _RDF 1.1 Concepts and Abstract Syntax_. W3C Recommendation. [online] Available at: <https://www.w3.org/TR/2014/REC-rdf11-concepts-20140225/> [Accessed 14 December 2018].     
          
6. IoT ONE, 2018. _Resource Description Framework (RDF)_. [image online] Available at: <https://www.iotone.com/files/term/resource-description-framework--rdf-_1.jpg> [Accessed 14 December 2018]. License: https://creativecommons.org/licenses/by/4.0/.                       
                     
7. Neumaier, S., Polleres, A., Steyskal, S. and Umbrich, J., 2017. Data Integration for Open Data on the Web. In: G. Ianni et al., _Reasoning Web. Semantic Interoperability on the Web_. Tutorial Lectures. Springer, pp.1-28.         
                
8. Hedden, H., 2015. Taxonomy Displays. _Bridging UX & Taxonomy Design_. [image online] Available at: <https://www.slideshare.net/HeatherHedden/taxonomy-displays-seattle-meetup> [Accessed 14 December 2018]. License: https://creativecommons.org/licenses/by/4.0/.                
                
9. _The Government of Rome in the Republic_, 2007. [image online] Available at: <https://pages.uoregon.edu/klio/maps/rr/const_system.jpg> [Accessed 14 December 2018]. License: https://creativecommons.org/licenses/by/4.0/.      
                                
10. Guarino, N., 1998. Formal Ontology and Information Systems. In _Proceedings of FOIS'98, Trento, Italy, 6-8 Junes 1998_, amended version. Amsterdam: IOS Press, pp.3-15.                    
                              
11. Studer, R., Benjamins, V. R. and Fensel., D., 1998. _Knowledge Engineering: Principles and methods, Data & Knowledge Engineering_. [online] Available at: <https://www.sciencedirect.com/science/article/pii/S0169023X97000566> [Accessed 14 December 2018].                 
                      
12. World Wide Web Consortium, 2009. _SKOS Simple Knowledge Organization System Primer_. Working Group Note. [online] Available at: <https://www.w3.org/TR/skos-primer/> [Accessed 14 December 2018].              
                              
13. World Wide Web Consortium, 2009. _SKOS Simple Knowledge Organization System Reference_. W3C Recommendation. [online] Available at: <https://www.w3.org/TR/skos-reference/> [Accessed 14 December 2018].    
            
14. World Wide Web Consortium, 2014. _RDF Schema 1.1_. W3C Recommendation. [online] Available at: <https://www.w3.org/TR/2014/REC-rdf-schema-20140225/> [Accessed 14 December 2018].                   
                       
15. _Linked Open Vocabularies_. [web page] Available at: <https://lov.linkeddata.es/dataset/lov>  [Accessed 14 December 2018]. License: https://creativecommons.org/licenses/by/4.0/.                        
                                   
16. World Wide Web Consortium, 2014. _JSON-LD 1.0. A JSON-based Serialization for Linked Data_. W3C Recommendation. [online] Available at: <http://www.w3.org/TR/2014/REC-json-ld-20140116/> [Accessed 14 December 2018].      
                 
17. World Wide Web Consortium, 2018. _JSON-LD 1.1. A JSON-based Serialization for Linked Data_. Editor's Draft. [online] Available at: <https://w3c.github.io/json-ld-syntax/> [Accessed 14 December 2018].                       
                                         
18. Sporny, M., 2012. _What is JSON-LD?_. [video online] Available at: <https://www.youtube.com/watch?v=vioCbTo3C-4>  [Accessed 14 December 2018].                                    
                             
19. Sporny, M., 2017. _JSON-LD: Core Markup_. [video online] Available at: <https://www.youtube.com/watch?v=UmvWk_TQ30A> [Accessed 14 December 2018].  
           
<br /><br />
         
## Interesting Resources

* **GLAM flavoured semantic web list**: https://github.com/ncarboni/GLAM-Semantic-Web
* **Awesome Ontologies for Digital Humanities**: https://github.com/albertmeronyo/awesome-humanities-ontologies
                        
              
                 
      
  
    

   
