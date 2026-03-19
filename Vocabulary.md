# OntologyToAPI Vocabulary

This page provides the technical definitions for the **OntologyToAPI** suite. This vocabulary is versioned and modularized to ensure findability and interoperability, following FAIR principles for ontological development.

## General Metadata
* **Version:** 1.0.10
* **Creator:** [ORCID 0000-0002-7620-0960](https://orcid.org/0000-0002-7620-0960)
* **Issued:** 2025-06-30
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

##### BusinessModel
* > **Type:** Class
* > **Description:** Represents a business model that is related with metadata and can have external code.

##### Parameter
* > **Type:** Class
* > **Description:** An parameter required to run an Business Model.

##### hasExternalCode
* > **Type:** Object Property
* > **Description:** A business model have some external code.
* > **Domain:** `bm:BusinessModel`
* > **Range:** `excode:ExternalCode`

##### hasParameter
* > **Type:** Object Property
* > **Description:** A business model with some endpoint url API parameters.
* > **Domain:** `bm:BusinessModel`
* > **Range:** `bm:Parameter`

##### requiresMetadata
* > **Type:** Object Property
* > **Constraints:** Inverse Functional Property
* > **Description:** The metadata required to achieve some goal of a business model.
* > **Domain:** `bm:BusinessModel`
* > **Range:** `md:Metadata`

##### hasOutputMetadata
* > **Type:** Object Property
* > **Constraints:** Inverse Functional Property
* > **Description:** The metadata that represent the output data of one API endpoint.
* > **Domain:** `bm:BusinessModel`
* > **Range:** `md:Metadata`

##### hasParameterLabel
* > **Type:** Data Property
* > **Description:** The label of a parameter.
* > **Domain:** `bm:Parameter`
* > **Range:** `xsd:string`

##### hasParameterType
* > **Type:** Data Property
* > **Description:** The data type of a parameter.
* > **Domain:** `bm:Parameter`
* > **Range:** `xsd:string`

---

## Module: Communication
Describes the technical protocols and connection details for data exchange.

##### CommunicationTechnology
* > **Type:** Class
* > **Description:** A class representing communication technology.

##### APICommunication
* > **Type:** Class
* > **Subclass of:** `comm:CommunicationTechnology`
* > **Description:** A class representing API-based communication.

##### DatabaseCommunication
* > **Type:** Class
* > **Subclass of:** `comm:CommunicationTechnology`
* > **Description:** A class representing communication with databases.

##### FileBasedCommunication
* > **Type:** Class
* > **Subclass of:** `comm:CommunicationTechnology`
* > **Description:** A class representing communication through file systems.

##### hasIPAddress
* > **Type:** Data Property
* > **Constraints:** Functional Property
* > **Description:** The internet protocol address.
* > **Domain:** `comm:CommunicationTechnology`
* > **Range:** `xsd:string`

##### hasPort
* > **Type:** Data Property
* > **Constraints:** Functional Property
* > **Description:** Has default port.
* > **Domain:** `comm:CommunicationTechnology`
* > **Range:** `xsd:integer`

##### hasConnectionString
* > **Type:** Data Property
* > **Constraints:** Functional Property
* > **Description:** connection string for databases (e.g., SQL and non-SQL databases).
* > **Domain:** `comm:DatabaseCommunication`
* > **Range:** `xsd:string`

##### hasRequestURL
* > **Type:** Data Property
* > **Constraints:** Functional Property
* > **Description:** has a request URL mainly for an API call.
* > **Domain:** `comm:APICommunication`
* > **Range:** `xsd:string`

##### usesMessageFormat
* > **Type:** Data Property
* > **Constraints:** Functional Property
* > **Description:** e.g., JSON, XML, Protobuf, Binary.
* > **Domain:** `comm:CommunicationTechnology`
* > **Range:** `xsd:string`

##### isStateful
* > **Type:** Data Property
* > **Constraints:** Functional Property
* > **Description:** whether the communication maintains state (e.g., WebSockets = true, REST = false).
* > **Domain:** `comm:CommunicationTechnology`
* > **Range:** `xsd:boolean`

---

## Module: Metadata
Represents the metadata concepts from multiple data sources.

##### Metadata
* > **Type:** Class
* > **Description:** The metadata of any kind of data.

##### Source
* > **Type:** Class
* > **Description:** The source of an given data.

##### hasSource
* > **Type:** Object Property
* > **Constraints:** Functional Property
* > **Description:** The metadata has some source of data.
* > **Domain:** `md:Metadata`
* > **Range:** `md:Source`

##### hasCommunicationTechnology
* > **Type:** Object Property
* > **Constraints:** Functional Property
* > **Description:** The metadata utilizes a communication technology to be achievable.
* > **Domain:** `md:Source`
* > **Range:** `comm:CommunicationTechnology`

##### hasQuery
* > **Type:** Data Property
* > **Constraints:** Functional Property
* > **Description:** an query to retrieve the data from a given source.
* > **Domain:** `md:Source`
* > **Range:** `xsd:string`

##### hasType
* > **Type:** Data Property
* > **Constraints:** Functional Property
* > **Description:** the metadata data type.
* > **Domain:** `md:Metadata`
* > **Range:** `xsd:string`

---

## Module: External Code
Represents concepts acting as an interface to external pieces of code.

##### ExternalCode
* > **Type:** Class
* > **Description:** is the literal representation of a external code within a system.

##### hasPythonFile
* > **Type:** Data Property
* > **Constraints:** Functional Property
* > **Description:** the python file path of an external code.
* > **Domain:** `excode:ExternalCode`
* > **Range:** `xsd:string`

##### hasFunction
* > **Type:** Data Property
* > **Constraints:** Functional Property
* > **Description:** a function name write in python.
* > **Domain:** `excode:ExternalCode`
* > **Range:** `xsd:string`

##### requiresLib
* > **Type:** Data Property
* > **Constraints:** Functional Property
* > **Description:** the libraries required to be dynamically imported to support the external code.
* > **Domain:** `excode:ExternalCode`
* > **Range:** `xsd:string`