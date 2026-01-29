## 3.1 - Using the Framework in python

```python
# ./main.py

from OntologyToAPI.core.APIGenerator import APIGenerator

if __name__ == "__main__":
	APIGen = APIGenerator(showLogs=True)
	APIGen.load_ontologies(paths=[
		"My_Ontologies/Metadata/platform_metadata.ttl",
	    "My_Ontologies/BusinessModels/platform_business_models.ttl"  
	])
	APIGen.serialize_ontologies()  
	api_app = APIGen.generate_api_routes()
```
## 3.2 - Processing data within a Business Model

Data can be accessed by a business model in two ways, from the API parameters data, or by the metadata configuration, this must be configured in the ontology previously, and can be accessed using the `data.params` and `data.metadata` parameters.

```python
# ./user_business_models.py

import numpy as np

async def optimize_matching_users(data):
	m_m_threshold = data.params["MinimunMatchThreshold"]
	users = data.metadata["FacesBook_Users_R"] 
	return generate_matchs(users, m_m_threshold)
```