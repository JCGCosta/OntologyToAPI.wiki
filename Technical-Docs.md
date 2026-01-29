## 5.1 - APIGenerator (Object)

```python
OntologyToAPI.core.APIGenerator.APIGenerator
```
#### Methods

> APIGenerator() -> OntologyToAPI.core.APIGenerator.APIGenerator (Constructor)
- showLogs : bool - Show the serialisation and configuration process when handling the ontologies and generating the API.

> load_ontologies() -> None
- paths : List[str] - Load a list of ontology files in .rdf .owl or .ttl.

> serialize_ontologies() -> None

> generate_api_routes() -> fastapi.FastAPI