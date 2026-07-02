# CreateSearchQuery1


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**types** | **List[str]** |  | [optional] 
**search** | **str** |  | [optional] 
**updated_at** | **str** |  | [optional] 
**categories** | **List[str]** |  | [optional] 
**tags** | **List[str]** |  | [optional] 
**status** | **List[str]** |  | [optional] 
**sort** | **str** |  | [optional] 
**organization_ids** | **List[str]** |  | [optional] 

## Example

```python
from openapi_client.models.create_search_query1 import CreateSearchQuery1

# TODO update the JSON string below
json = "{}"
# create an instance of CreateSearchQuery1 from a JSON string
create_search_query1_instance = CreateSearchQuery1.from_json(json)
# print the JSON string representation of the object
print CreateSearchQuery1.to_json()

# convert the object into a dict
create_search_query1_dict = create_search_query1_instance.to_dict()
# create an instance of CreateSearchQuery1 from a dict
create_search_query1_from_dict = CreateSearchQuery1.from_dict(create_search_query1_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


