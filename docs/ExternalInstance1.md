# ExternalInstance1


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**group_id** | **str** |  | 
**asset_id** | **str** |  | 
**product_api_version** | **str** |  | 
**is_public** | **bool** |  | 
**type** | **str** |  | 
**endpoint_uri** | **str** |  | 
**name** | **str** |  | 
**organization_id** | **str** |  | [optional] 
**created_by** | **str** |  | [optional] 
**created_date** | **str** |  | [optional] 
**updated_date** | **str** |  | [optional] 

## Example

```python
from openapi_client.models.external_instance1 import ExternalInstance1

# TODO update the JSON string below
json = "{}"
# create an instance of ExternalInstance1 from a JSON string
external_instance1_instance = ExternalInstance1.from_json(json)
# print the JSON string representation of the object
print ExternalInstance1.to_json()

# convert the object into a dict
external_instance1_dict = external_instance1_instance.to_dict()
# create an instance of ExternalInstance1 from a dict
external_instance1_from_dict = ExternalInstance1.from_dict(external_instance1_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


