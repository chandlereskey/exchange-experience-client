# CreateExternalInstance


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**endpoint_uri** | **str** |  | 
**is_public** | **bool** |  | [optional] 
**name** | **str** |  | 

## Example

```python
from openapi_client.models.create_external_instance import CreateExternalInstance

# TODO update the JSON string below
json = "{}"
# create an instance of CreateExternalInstance from a JSON string
create_external_instance_instance = CreateExternalInstance.from_json(json)
# print the JSON string representation of the object
print CreateExternalInstance.to_json()

# convert the object into a dict
create_external_instance_dict = create_external_instance_instance.to_dict()
# create an instance of CreateExternalInstance from a dict
create_external_instance_from_dict = CreateExternalInstance.from_dict(create_external_instance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


