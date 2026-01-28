## 3.1 - Using the Framework in python

```python
# ./main.py

from OntologyToAPI.core.APIGenerator import APIGenerator

if __name__ == "__main__":
	APIGen = APIGenerator(showLogs=True)
	APIGen.load_ontologies(paths=[
		"My_Ontologies/Metadata/Welding_Data.ttl",
	    "My_Ontologies/BusinessModels/Optimization_Models.ttl"  
	])
	APIGen.serialize_ontologies()  
	api_app = APIGen.generate_api_routes()
```
## 3.2 - Processing data within a Business Model

```python
# ./user_business_models.py

import numpy as np

async def optimize_matching_users(data):
	
```