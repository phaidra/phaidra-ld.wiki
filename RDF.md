[1. Contextual framework: _Web of Data_](#-1.-contextual-framework:-web-of-data)    

[2. Data representation: RDF and ontologies](#-2.-data-representation:-RDF-and-ontologies)

## 1. Contextual framework: _Web of Data_
* ### Key concepts of the _Web of Data_:


**1)** **Associations** among every bit of information (and not among documents):

Tim Berners Lee developed the idea of the Semantic Web as a machine-readable network of information, a navigable web of knowledge crafted for computers: a comprehensive, open infrastructure for publishing information and building connections between your data and other data on the Internet.
The term 'association' would thus refer to both relationships manually encoded in RDF and relationships automatically inferred by software agents.          
      
       
**2)** Render data **understandable** by computers so that automatic agents can access, interpret and aggregate data:

I.e. add semantics, meaning, thus knowledge to data: express explicitly the meaning and context of data by giving their formal definition. 
At some extent, this means to render explicit the process through which people acquire knowledge: what is the object I am talking about and how it relates with other resources.  


**3)** Make computers gain associative memory and be able to **automatically reason over linked knowledge** (what is called _logical deduction_):

At the basis of Semantic Web there is the assumption that computers can access to both a structured set of information and a set of inference rules which they can automatically reason on.
***


* ### How to create a _Web of Data_: the _Linked Data_ principles
(Source: (https://www.w3.org/DesignIssues/LinkedData.html))

1) Use URIs as names for things

2) Use HTTP URIs so that people can look up those names → if someone clicks on an URI in a Web browser, the browser would retrieve some information about the thing represented by the identifier 

3) When someone looks up a URI, provide useful information, using the standards (RDF, SPARQL) → provide data with meaning and context 

4) Include links to other URIs. so that they can discover more things   
    
     
## 2.  Data representation: RDF and ontologies     
* ### RDF Components

The means by which the Semantic Web associate data is **RDF (Resource Description Framework)**, an abstract model and format to describe the **relationships** among information. 

► RDF can be used to create a machine-interpretable description about any data, including documents, people, physical objects, and abstract concepts: it is the means to simply express some assertions on the world     
► RDF  is a language for representing information about resources in the Web    
     
     
RDF is based on the _predicate logic_ (also called _first-order logic_): according to this logic, information is expressible with assertions called **_statements_**, where each statement expresses something about a resource.    

Each statement takes the form of a _triple_ made of three elements: _subject_, _predicate_, _object_ (see Fig. 1). The _subject_ is the thing you are describing, the _predicate_ is a property, attribute or relationship you are attributing to that thing in order to describe it, and the _object_ is the value of that property.    

The RDF's ability of associating data lies on the fact that the subject of a triple could be at the same time in the object position of another triple (see fig. 2): RDF is then able to interlink the two triples.   
   


* ### Modelling RDF   
An RDF statement can be **modelled in two ways**, without changing its meaning or its truth value. You can represent an RDF statement:

* as a **triple**, which looks like a sentence. For ex:

Subject:    
Predicate:     
Object:    

* as a **graph segment** (see Fig. 2) consisting of two nodes with a directed edge between them. In the graph version, the start node is the subject, the target node is the object, and the edge is the predicate pointing from the subject to the object. Thus every RDF statement is a statement regarding some relationship a subject has to an object.
   
