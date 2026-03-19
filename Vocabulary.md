# OntologyToAPI Vocabulary

This page provides the technical definitions for the OntologyToAPI suite. This vocabulary is versioned and modularized to ensure findability and interoperability.

## General Metadata
* **Version:** 1.0.10
* **Creator:** [ORCID 0000-0002-7620-0960](https://orcid.org/0000-0002-7620-0960)
* **Last Modified:** 2026-02-21

## Namespaces & Prefixes
| Prefix | URI |
| :--- | :--- |
| `bm:` | `http://www.cedri.com/OntologyToAPI-BusinessModel#` |
| `comm:` | `http://www.cedri.com/OntologyToAPI-Communications#` |
| `excode:` | `http://www.cedri.com/OntologyToAPI-ExternalCode#` |
| `md:` | `http://www.cedri.com/OntologyToAPI-Metadata#` |

---

## Module: Business Model
Defines the business logic interfaces and their relationships with metadata and code.

### bm:BusinessModel
> **Type:** Class  
> **Description:** Represents a business model that is related with metadata and can have external code.

### bm:Parameter
> **Type:** Class  
> **Description:** A parameter required to run a Business Model.

### bm:hasExternalCode
> **Type:** Object Property  
> **Description:** Links a business model to its external code implementation.

### bm:hasParameter
> **Type:** Object Property  
> **Description:** A business model with some endpoint URL API parameters.

### bm:requiresMetadata
> **Type:** Object Property (Inverse Functional)  
> **Description:** The metadata required to achieve some goal of a business model.

### bm:hasOutputMetadata
> **Type:** Object Property (Inverse Functional)  
> **Description:** The metadata that represent the output data of one API endpoint.

### bm:hasParameterLabel
> **Type:** Data Property (`xsd:string`)  
> **Description:** The label associated with a business model parameter.

### bm:hasParameterType
> **Type:** Data Property (`xsd:string`)  
> **Description:** The specific data type of a business model parameter.

---

## Module: Communication
Describes the technical protocols and connection details for data exchange.

### comm:CommunicationTechnology
> **Type:** Class  
> **Description:** A base class representing any communication technology.

### comm:APICommunication
> **Type:** Class (Subclass of `CommunicationTechnology`)  
> **Description:** A class representing API-based communication.

### comm:DatabaseCommunication
> **Type:** Class (Subclass of `CommunicationTechnology`)  
> **Description:** A class representing communication with databases.

### comm:FileBasedCommunication
> **Type:** Class (Subclass of `CommunicationTechnology`)  
> **Description:** A class representing communication through file systems.

### comm:MessageQueueCommunication
> **Type:** Class (Subclass of `CommunicationTechnology`)  
> **Description:** A class representing message broker or queue-based communication.

### comm:hasIPAddress
> **Type:** Data Property (Functional, `xsd:string`)  
> **Description:** The internet protocol address of the technology.

### comm:hasPort
> **Type:** Data Property (Functional, `xsd:integer`)  
> **Description:** The default port used for communication.

### comm:hasConnectionString
> **Type:** Data Property (Functional, `xsd:string`)  
> **Description:** Connection string for databases (e.g., SQL and non-SQL databases).

### comm:hasRequestURL
> **Type:** Data Property (Functional, `xsd:string`)  
> **Description:** A request URL mainly for an API call.

### comm:usesMessageFormat
> **Type:** Data Property (Functional, `xsd:string`)  
> **Description:** The format used for messages, such as JSON, XML, or Protobuf.

### comm:isStateful
> **Type:** Data Property (Functional, `xsd:boolean`)  
> **Description:** Whether the communication maintains state (e.g., WebSockets = true, REST = false).

---

## Module: Metadata
Represents the metadata concepts extracted from multiple data sources.

### md:Metadata
> **Type:** Class  
> **Description:** The metadata of any kind of data.

### md:Source
> **Type:** Class  
> **Description:** The source of a given data.

### md:hasSource
> **Type:** Object Property (Functional)  
> **Description:** Links metadata to its corresponding data source.

### md:hasCommunicationTechnology
> **Type:** Object Property (Functional)  
> **Description:** Specifies the communication technology utilized to access the data source.

### md:hasQuery
> **Type:** Data Property (Functional, `xsd:string`)  
> **Description:** A query to retrieve data from a given source.

### md:hasType
> **Type:** Data Property (Functional, `xsd:string`)  
> **Description:** The specific data type defined in the metadata.

---

## Module: External Code
Defines the literal representation and interface for external code blocks.

### excode:ExternalCode
> **Type:** Class  
> **Description:** The literal representation of external code within a system.

### excode:hasPythonFile
> **Type:** Data Property (Functional, `xsd:string`)  
> **Description:** The file path to the Python script containing the external code.

### excode:hasFunction
> **Type:** Data Property (Functional, `xsd:string`)  
> **Description:** The name of the Python function to be executed.

### excode:requiresLib
> **Type:** Data Property (Functional, `xsd:string`)  
> **Description:** Libraries required to be dynamically imported to support the code execution.

---