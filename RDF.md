[1. Contextual framework: what we mean by _Web of Data_?](#-1.-contextual-framework:-what-we-mean-by-web-of-data)    

[2. Data representation: RDF](#-2.-data-representation:-RDF)    
    
[3. Data representation: Ontologies](#-3.-data-representation:-Ontologies)


## 1. Contextual framework: what we mean by _Web of Data_?        
      
* ### Core of the _Web of Data_:      
          
**1)** **Associations** between every bit of information, and not between documents:

Tim Berners Lee developed the idea of the Semantic Web as a machine-readable network of information, a truly navigable web of knowledge crafted for computers: a comprehensive, open infrastructure for publishing information and building connections between real things in the world (actually, this was his idea for the World Wide Web from the very beginning: see this talk by James Hendler at SWIB18 Conference https://www.youtube.com/watch?v=FchE3ktj7U0&feature=youtu.be).
Here the term 'association' refers to both relationships manually encoded in RDF and relationships automatically inferred by software agents.             
              
►    Outcomes: powerful data sharing and integration.            
                              
                 
       
**2)**  Render data **understandable** by computers (and not only by humans) so that automatic agents can access, interpret and aggregate data:

I.e. **add semantics, meaning,** thus knowledge to data: express explicitly the meaning and context of data by giving their formal definition.    
With provided context, for example, a search engine would be able to recognise whether web pages are talking about the jaguar as the animal or the jaguar as the car.    
This means render explicit the process through which people acquire knowledge and tend to think: what is the object I am talking about and how it relates with other resources.      
             
►   Outcomes: efficient communication and much more meaningful information discovery.              
                                                  
                                             
**3)** Make computers gain associative memory like humans and be able to **automatically reason over linked knowledge**: what is called _logical deduction_.   
    
At the basis of Semantic Web there is the assumption that computers can access both a structured set of information and a set of inference rules (which are made possible by ontologies) through which automatically reason.        
           
►   Outcome: alternate, even serendipitous, forms of resource and information discovery.



* ### How to create a _Web of Data_: the _Linked Data_ principles
(Source: (https://www.w3.org/DesignIssues/LinkedData.html))

1) Use URIs as names for things

2) Use HTTP URIs so that people can look up those names → _if someone clicks on an URI in a Web browser, the browser would retrieve some information about the thing represented by the identifier_ 

3) When someone looks up a URI, provide useful information, using the standards (RDF, SPARQL) → _provide data with meaning and context _

4) Include links to other URIs. so that they can discover more things    
                                              
This is what is referred to as **Linked Data (LD)**: the use of a set of technologies and standards to create machine-readable interconnected collections of data from diverse domains   
                                                            
                                        
                                                 
                                                                  
## 2.  Data representation: RDF   
      
* ### RDF Components    
     
The means by which the Semantic Web associate data is **RDF (Resource Description Framework)**, an abstract model and format to describe the **relationships** among information.    
Being a language for representing information about resources in the Web, it can be used to create a machine-interpretable description about any data, including documents, people, physical objects, and abstract concepts.      
     
RDF is based on the _predicate logic_ (also called _first-order logic_): according to this logic, **information is expressible** with assertions called _statements_, where each statement expresses something about a resource.   
    
Each statement takes the form of a triple made of three elements:   
* _subject_ =  the thing you are describing   
* _predicate_ =  the property, attribute or relationship you are attributing to that thing in order to describe it   
* _object_ = the value of that property.   
   
RDF's ability of associating data lies on the fact that the subject of a triple could be at the same time in the object position of another triple: RDF is then able to interlink the two triples.   
    
RDF thus simply expresses some assertions on the world, i.e. unambiguous information stating relationships among objects, resources, persons, real world facts, which are processable by computers, too.      
    
     

* ### Modelling RDF   
      
Each RDF statement (subject-predicate-object) can be **modelled** in two ways, without changing its meaning or its truth value.   
    
Suppose we have a digital representation of an Ancient Greek pot and we want to state this this object is an image.
We can model this statement as:   
1. a **triple**, which looks like a sentence:   
    
2. a **graph segment** consisting of two _nodes_ with a directed _edge_ between them.   
In the graph version, the start node is the subject, the target node is the object, and the edge is the predicate pointing from the subject to the object. Thus every RDF statement is a statement regarding some relationship a subject has to an object.   
       

* ### Types of RDF data   
    
An RDF statement is intended to be consumed by software. In other words, it is written in such a way that a computer can **unambiguously identify** each of its components so that it can relate them to other statements. According to this, each component should consist of **unique identifiers (IRIs)**, which both uniquely identify a thing and provide a pointer to it (as in the above example).   
     
However, **an object does not have to be an IRI**, and this is the only exception to RDF’s IRI requirement. An object can be also a data value (_literal value_) such as a number, a date, a string, or some other data type.    
So, the previous example could be extended with other RDF objects as in the following picture:    
     
     

* ### RDF serializations    
     
In its turn RDF can be serialized in different formats, i.e. it can be expressed using different syntaxes.     
The main serializations are:    
* RDF/XML: it is the standard interchange format for Semantic Web data. It is very difficult to read.    
* Turtle (Terse RDF Triple Language): it is well suited for human comprehension (easy to read). It can almost seem at times like English language sentences.     
* Notation 3, or N3: similar to Turtle.     
* JSON-LD: JSON syntax for RDF data. → It is the one which will be used in Phaidra platform    
* RDFa: format for embedding triples into HTML. It defines a handful of HTML attributes that can be used with existing HTML markup elements to encode RDF into various contexts such as Web or XML pages.    
     
   
        
## 3. Data representation: Ontologies   
      
RDF (and RDF serializations) cannot be understood without taking in consideration the nature and the role of ontologies.
In the contextual introduction of this page we have mentioned that, as one of the key points of the Semantic Web, each term and relationship need a formal definition in order to be understood by computers. Indeed, RDF would require that you be able to **relate any subject, predicate or object URI to a vocabulary**, such as a taxonomy or ontology: a vocabulary identifies what the URI is, making explicit the basic concept the term references to. 
RDF has its own vocabulary (ex. rdf:property, rdf:type, etc), which is usually extended using other vocabularies in order to describe objects and their properties. We will list in a moment what are the main Linked Open Vocabularies; first, we will need an explanation of what an ontology is, and why this term is quite always used in conjunction with the term _vocabulary_.     
      

* ### Ontologies and vocabularies     
     
Ontologies / vocabularies can be considered the key enablers for the Semantic Web since:     
* they provide **context**, i.e. a machine readable description of concepts, terms, and relationships within a knowledge domain (field of interest, discipline).    
* they are the sources for providing resources of a shared **meaning** in a given domain of knowledge: meaning, in terms of human knowledge, consists on * what a thing is and what are its relationships with the other things in that portion of world.    
        
Per se, the term _ontology_ refers to both an ontology in its simple form (taxonomy, controlled vocabulary, thesaurus) and its formal and much more complex one. However, there are some differences:    
                               
                                   
                                 
* Taxonomies, thesauri or controlled vocabularies (ex. COAR Resource Type Vocabulary) are structured collections of terms used to describe a field of interest or area of concern. Each term has its definition and terms are in **hierarchical** (parent-child) or **associative** relationship to other terms.                                     
                                                    ↓      
These can be classified as **semi-formal ontologies**. A thesaurus or classification scheme does not have a formal semantics and it does not assert any fact or axiom on how a piece of world is structured. It only identifies and describes, in natural and informal language, a set of ideas or meanings called concepts which can be organised in structures, i.e. hierarchies and associations.     
In this sense thesauri serve only to provide a simple and intuitive map (and not a logic representation) of a certain knowledge domain: this map may then be used as an aid to organise and retrieve objects in that particular domain.                 
                                                                                                         
                        
* Controlled vocabularies in their turn may be part of an ontology. Ontologies (in the strict sense) are more complex and more formal knowledge representations.                                                
                                                    ↓       
Imagine you are doing a research on the history of Roman Empire and in order to focus on a specific aspect, you need first to explain how Roman society was organised. You will describe the empire's territorial organisation and explain what a "province" was in Ancient Rome, you will detail the history of the Roman political structure and then focus on a specific instance in time, and so on.      
When describing things within a particular domain, it is essential to take into account the nature of the domain, in terms of objects' categories and classes, which relationships may exist among objects and which rules these relationships need to follow in order to be valid. The term _ontology_ usually refers to this group of meta-information.       
                       
Although it derives from an Aristotelian concept, in computer science context an ontology is a formal specification of a **conceptualization** of a piece of our world that define in a machine-readable manner, through **axioms and facts** (thus in an ontology representation language),     
- the concepts in a domain ("entities")
- their attributes ("properties")
- the individuals ("instances")
- the relationships between them
It thus formally describes concepts and relationships which can exist in some community.
    

   
