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

### BusinessModel
> **Type:** Class  
> **Description:** Represents a business model that is related with metadata and can have external code.

### Parameter
> **Type:** Class  
> **Description:** A parameter required to run a Business Model.

### hasExternalCode
> **Type:** Object Property  
> **Description:** Links a business model to its external code implementation.

### hasParameter
> **Type:** Object Property  
> **Description:** A business model with some endpoint URL API parameters.

### requiresMetadata
> **Type:** Object Property (Inverse Functional)  
> **Description:** The metadata required to achieve some goal of a business model.

### hasOutputMetadata
> **Type:** Object Property (Inverse Functional)  
> **Description:** The metadata that represent the output data of one API endpoint.

### hasParameterLabel
> **Type:** Data Property (`xsd:string`)  
> **Description:** The label associated with a business model parameter.

### hasParameterType
> **Type:** Data Property (`xsd:string`)  
> **Description:** The specific data type of a business model parameter.

---

## Module: Communication
Describes the technical protocols and connection details for data exchange.

### CommunicationTechnology
> **Type:** Class  
> **Description:** A base class representing any communication technology.

### APICommunication
> **Type:** Class (Subclass of `CommunicationTechnology`)  
> **Description:** A class representing API-based communication.

### DatabaseCommunication
> **Type:** Class (Subclass of `CommunicationTechnology`)  
> **Description:** A class representing communication with databases.

### FileBasedCommunication
> **Type:** Class (Subclass of `CommunicationTechnology`)  
> **Description:** A class representing communication through file systems.

### MessageQueueCommunication
> **Type:** Class (Subclass of `CommunicationTechnology`)  
> **Description:** A class representing message broker or queue-based communication.

### hasIPAddress
> **Type:** Data Property (Functional, `xsd:string`)  
> **Description:** The internet protocol address of the technology.

### hasPort
> **Type:** Data Property (Functional, `xsd:integer`)  
> **Description:** The default port used for communication.

### hasConnectionString
> **Type:** Data Property (Functional, `xsd:string`)  
> **Description:** Connection string for databases (e.g., SQL and non-SQL databases).

### hasRequestURL
> **Type:** Data Property (Functional, `xsd:string`)  
> **Description:** A request URL mainly for an API call.

### usesMessageFormat
> **Type:** Data Property (Functional, `xsd:string`)  
> **Description:** The format used for messages, such as JSON, XML, or Protobuf.

### isStateful
> **Type:** Data Property (Functional, `xsd:boolean`)  
> **Description:** Whether the communication maintains state (e.g., WebSockets = true, REST = false).

---

## Module: Metadata
Represents the metadata concepts extracted from multiple data sources.

### Metadata
> **Type:** Class  
> **Description:** The metadata of any kind of data.

### Source
> **Type:** Class  
> **Description:** The source of a given data.

### hasSource
> **Type:** Object Property (Functional)  
> **Description:** Links metadata to its corresponding data source.

### hasCommunicationTechnology
> **Type:** Object Property (Functional)  
> **Description:** Specifies the communication technology utilized to access the data source.

### hasQuery
> **Type:** Data Property (Functional, `xsd:string`)  
> **Description:** A query to retrieve data from a given source.

### hasType
> **Type:** Data Property (Functional, `xsd:string`)  
> **Description:** The specific data type defined in the metadata.

---

## Module: External Code
Defines the literal representation and interface for external code blocks.

### ExternalCode
> **Type:** Class  
> **Description:** The literal representation of external code within a system.

### hasPythonFile
> **Type:** Data Property (Functional, `xsd:string`)  
> **Description:** The file path to the Python script containing the external code.

### hasFunction
> **Type:** Data Property (Functional, `xsd:string`)  
> **Description:** The name of the Python function to be executed.

### requiresLib
> **Type:** Data Property (Functional, `xsd:string`)  
> **Description:** Libraries required to be dynamically imported to support the code execution.

---