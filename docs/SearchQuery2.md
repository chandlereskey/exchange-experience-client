# SearchQuery2


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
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
from openapi_client.models.search_query2 import SearchQuery2

# TODO update the JSON string below
json = "{}"
# create an instance of SearchQuery2 from a JSON string
search_query2_instance = SearchQuery2.from_json(json)
# print the JSON string representation of the object
print SearchQuery2.to_json()

# convert the object into a dict
search_query2_dict = search_query2_instance.to_dict()
# create an instance of SearchQuery2 from a dict
search_query2_from_dict = SearchQuery2.from_dict(search_query2_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


