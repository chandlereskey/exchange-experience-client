# ExternalInstance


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
from openapi_client.models.external_instance import ExternalInstance

# TODO update the JSON string below
json = "{}"
# create an instance of ExternalInstance from a JSON string
external_instance_instance = ExternalInstance.from_json(json)
# print the JSON string representation of the object
print ExternalInstance.to_json()

# convert the object into a dict
external_instance_dict = external_instance_instance.to_dict()
# create an instance of ExternalInstance from a dict
external_instance_from_dict = ExternalInstance.from_dict(external_instance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


