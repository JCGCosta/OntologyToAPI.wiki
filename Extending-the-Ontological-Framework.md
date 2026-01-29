## 2.1 - Ontological Framework

- The following classes, relationships and data properties serve as a semantic blueprint for both metadata and business models.

<img src="https://github.com/JCGCosta/OntologyToAPI/blob/master/OntologicalFramework.jpg?raw=true" alt="AbstractOntologyClasses" title="Abstract Ontology Classes.">

---

The ontological framework is composed of four main modules:

  - **Metadata Ontology Module:** This module defines the essential classes and properties required to describe the metadata and its sources (e.g. Query to be executed on the CommunicationTechnology).
  - **BusinessModel Ontology Module:** This module captures the specific business logic and rules governing some operation, it requires an ExternalCode realisation, and it can require any metadata or parameter (To be sent in the API request).
  - **ExternalCode Ontology Module:** This module has all the technical details to connect to an external code, it also adds the possibility to dynamically require python packages.
  - **Communications Ontology Module:** This module describes the communication technologies that can be used to fetch the data of some metadata in multiple forms (e. g. API, File, By Socket, Message Queue and Database Connection).

---

For the matter of sampling as we go through the tutorial the ontologies are gonna be specified in the Turtle syntax, as it is a human-readable text file format used to store data for the Semantic Web.

First you will be required to create a new .ttl file and add the following prefixes to access all the modules of the OntologyToAPI Framework.

```turtle
@prefix md:  <http://www.cedri.com/OntologyToAPI-Metadata#> .
@prefix comm:  <http://www.cedri.com/OntologyToAPI-Communications#> .
@prefix bm:  <http://www.cedri.com/OntologyToAPI-BusinessModel#> .
@prefix excode:  <http://www.cedri.com/OntologyToAPI-ExternalCode#> .
```

The following modules are necessary, because some automated operation in the library required the execution of sparkQL queries using concepts defined by the W3C standards (e.g. rdfs:subClassOf, rdf:type and more).

```turtle
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .  
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .  
@prefix owl: <http://www.w3.org/2002/07/owl#> .
```

## 2.2 - Creating a Metadata Ontology for your own knowledge domain and data.

The initial required prefix is the prefix that address the current file concepts.

```turtle
# ./platform_metadata.ttl

@prefix : <http://www.example.com/platform_sample_metadata#> .
<http://www.example.com/platform_sample_metadata> rdf:type owl:Ontology .
```

After setting up your first Metadata Ontology file with the initial prefixes, you are invited to import your own domain knowledge concepts to the current ontology (For the matter of sampling the domain knowledge will be [FOAF](https://xmlns.com/foaf/spec/) which is a widely used ontology and its specification can be found online).

```turtle
# ./platform_metadata.ttl

@prefix foaf: <https://xmlns.com/foaf/spec/> .
```

After all prefixes being settle, the first step is to connect your own class concepts with the OntologyToAPI framework concepts.

```turtle 
# ./platform_metadata.ttl

:FacesBook_Users rdfs:subClassOf foaf:Group ,
								 md:Metadata . 
:FacesBook_Users rdfs:comment "Represents the user from a online social platform." .
```

Configuring a database connection with a Mongo database as example (The full list can be found at [supported technologies](https://github.com/JCGCosta/OntologyToAPI?tab=readme-ov-file#supported-communication-technologies-are-currently)) (You may also notice that the user and password may be visible in the ontology, but in further versions we expect to add other connection concerns for security purposes).

```turtle
# ./platform_metadata.ttl

:MySQL_DB rdf:type owl:NamedIndividual , comm:DatabaseCommunication ;  
         comm:hasConnectionString "mysql+aiomysql://<USERNAME>:<PASSWORD>@<IP>:<PORT>/<DATABASE_NAME>" ;  
         comm:usesTechnology "MYSQL" .
```

Now you need to configure at least one data source for your data.

```turtle
# ./platform_metadata.ttl

:FacesBook_Users_S rdf:type owl:NamedIndividual , md:Source ;  
				   md:hasCommunicationTechnology :MySQL_DB ;  
				   md:hasDescription "Retrieves ALL users from the FacesBook plaform from the Mongo Database." .  
				   md:hasQuery "SELECT * FROM users;" .
```

And finally connect your metadata concept with the source you already created.

```turtle
# ./platform_metadata.ttl

:FacesBook_Users_R rdf:type owl:NamedIndividual , :FacesBook_Users ;  
                  md:hasSource :FacesBook_Users_S ;  
                  md:hasType "dict" .
```
## 2.3 - Creating a Business Model Ontology for your own knowledge domain and data.

The initial required prefix is the prefix that address the current file concepts (Don't forget to also include the prefixes from the OntologyToAPI modules referred above).

```turtle
# ./platform_business_models.ttl

@prefix : <http://www.example.com/platform_sample_business_models#> .
```

After setting up your first Business Model Ontology file with the initial prefixes, you can also include a metadata ontology to your business model to execute with the data you already configured before.

```turtle
# ./platform_business_models.ttl

@prefix FacesBook: <http://www.example.com/platform_sample_metadata#> .
```

For best practices, include the import description in your ontology header.

```turtle
# ./platform_business_models.ttl

<http://www.example.com/platform_sample_business_models> rdf:type owl:Ontology ; 
	owl:imports <http://www.example.com/platform_sample_metadata/1.0.0> .
```

First, when all prefixes and initial preparation are settle, create a business model class with the OntologyToAPI framework concepts.

```turtle
# ./platform_business_models.ttl

:MatchingUsersInterests rdf:type owl:Class ;  
					    rdfs:subClassOf bm:BusinessModel ;  
					    rdfs:comment "Calculate a matrix of most compactible users based on their personal interests." .
```

You may also require API parameters to be passed to your business model before execution. (Attention the parameter type defines which data will be possible to be passed to the business model, and the available types are: str, float, int, bool, UploadFile, and any other file type FastAPI supports to be passed as [query params](https://fastapi.tiangolo.com/tutorial/query-params/).)

```turtle
# ./platform_business_models.ttl

:MinMThreshold rdf:type owl:NamedIndividual , bm:Parameter ;  
               bm:hasParameterLabel "MinimunMatchThreshold" ;  
               bm:hasParameterType "float" .
```

In the next step, you will be required to configure the data processing external code, in which data will be managed and the results are gonna be made available by the API.

```turtle
# ./platform_business_models.ttl

:MatchingUsersFunction rdf:type owl:NamedIndividual ,  
                                excode:ExternalCode ;  
                       excode:hasFunction "optimize_matching_users" ;  
                       excode:hasPythonFile "./user_business_models.py" ;  
                       excode:requiresLib "numpy" .
```

Then finally connect your business model concept with the external code and metadata you already configured.

```turtle
# ./platform_business_models.ttl

:MUInterests_R rdf:type owl:NamedIndividual , :MatchingUsersInterests ;  
               bm:hasExternalCode :MatchingUsersFunction ;  
               bm:hasParameter :MinMThreshold .
               bm:requiresMetadata FacesBook:FacesBook_Users_R ;
```

---
> From now on you must be ready to go and create your own ontological specification importing the [Ontology Modules](https://github.com/JCGCosta/OntologyToAPI/tree/master/OntologicalFramework) and extending it. You can do this by using the Protégé ontology editor (https://protege.stanford.edu/). Or if you prefer you can use any text editor to create your ontology files in the supported formats (.ttl, .rdf, .owl).