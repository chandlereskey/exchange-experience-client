# CreateExternalInstance1


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**endpoint_uri** | **str** |  | 
**is_public** | **bool** |  | [optional] 
**name** | **str** |  | 

## Example

```python
from openapi_client.models.create_external_instance1 import CreateExternalInstance1

# TODO update the JSON string below
json = "{}"
# create an instance of CreateExternalInstance1 from a JSON string
create_external_instance1_instance = CreateExternalInstance1.from_json(json)
# print the JSON string representation of the object
print CreateExternalInstance1.to_json()

# convert the object into a dict
create_external_instance1_dict = create_external_instance1_instance.to_dict()
# create an instance of CreateExternalInstance1 from a dict
create_external_instance1_from_dict = CreateExternalInstance1.from_dict(create_external_instance1_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


