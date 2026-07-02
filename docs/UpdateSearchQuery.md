# UpdateSearchQuery


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**types** | **List[str]** |  | [optional] 
**search** | **str** |  | [optional] 
**updated_at** | **str** |  | [optional] 
**categories** | **List[str]** |  | [optional] 
**fields** | **List[str]** |  | [optional] 
**tags** | **List[str]** |  | [optional] 
**status** | **List[str]** |  | [optional] 
**sort** | **str** |  | [optional] 
**organization_ids** | **List[str]** |  | [optional] 

## Example

```python
from openapi_client.models.update_search_query import UpdateSearchQuery

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateSearchQuery from a JSON string
update_search_query_instance = UpdateSearchQuery.from_json(json)
# print the JSON string representation of the object
print UpdateSearchQuery.to_json()

# convert the object into a dict
update_search_query_dict = update_search_query_instance.to_dict()
# create an instance of UpdateSearchQuery from a dict
update_search_query_from_dict = UpdateSearchQuery.from_dict(update_search_query_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


