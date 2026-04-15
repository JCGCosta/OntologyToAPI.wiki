## 1.1 - Installing the Package

```bash
pip install -U ontologytoapi
```

- A minimal example of implementation / quick start guide can be found at [Quick Start Guide](https://github.com/JCGCosta/OntologyToAPI/wiki/Quick-Start-Guide).

- To check the current supported communication technologies and connectors please refer to the following link: [Supported Technologies](https://github.com/JCGCosta/OntologyToAPI?tab=readme-ov-file#supported-communication-technologies-are-currently).

## 1.2 - Ontological Framework

The ontological framework serves as a highly abstract blueprint for the definition of individuals (concretizations) of business metadata and code implementations. The library utilizes these concretizations to generate the API gateway endpoints, to allow users to interact with the business functionalities.

> A full illustration of this framework hierachy along with an example on how to extend both the metadata and business model ontologies for your own specific use case is available at [Extending the Ontological Framework](https://github.com/JCGCosta/OntologyToAPI/wiki/Extending-the-Ontological-Framework).

In order to maintain the ontology reusable, the hole [vocabulary/namespaces](https://github.com/JCGCosta/OntologyToAPI/wiki/Vocabulary) and ontological contraints and descriptions alongside with its .TTL file are available in the following permanent links in the wiki:

- [Metadata Ontology](https://github.com/JCGCosta/OntologyToAPI/wiki/OntologyToAPI_Metadata): [MD_RawTTLFile](https://github.com/JCGCosta/OntologyToAPI/blob/master/OntologicalFramework/OntologyToAPI-Metadata.ttl)
- [Business Model Ontology](https://github.com/JCGCosta/OntologyToAPI/wiki/OntologyToAPI_BusinessModel): [BM_RawTTLFile](https://github.com/JCGCosta/OntologyToAPI/blob/master/OntologicalFramework/OntologyToAPI-BusinessModel.ttl)
- [Communications Ontology](https://github.com/JCGCosta/OntologyToAPI/wiki/OntologyToAPI_Communication): [Comm_RawTTLFile](https://github.com/JCGCosta/OntologyToAPI/blob/master/OntologicalFramework/OntologyToAPI-Communication.ttl)
- [External Code Ontology](https://github.com/JCGCosta/OntologyToAPI/wiki/OntologyToAPI_ExternalCode): [ExCode_RawTTLFile](https://github.com/JCGCosta/OntologyToAPI/blob/master/OntologicalFramework/OntologyToAPI-ExternalCode.ttl)

## 1.3 - Library Usage

A [descriptive implementation](https://github.com/JCGCosta/OntologyToAPI/wiki/Generating-your-API) and [python package documentation](https://github.com/JCGCosta/OntologyToAPI/wiki/Technical-Docs) can also be found in this wiki.