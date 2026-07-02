# FieldConfiguration


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**display_name** | **str** |  | [optional] 
**data_type** | **str** |  | [optional] 
**tag_key** | **str** | The tag key, should be a kebab cased string | [optional] 
**asset_type_restrictions** | **List[str]** |  | [optional] 
**accepted_values** | **List[str]** |  | [optional] 

## Example

```python
from openapi_client.models.field_configuration import FieldConfiguration

# TODO update the JSON string below
json = "{}"
# create an instance of FieldConfiguration from a JSON string
field_configuration_instance = FieldConfiguration.from_json(json)
# print the JSON string representation of the object
print FieldConfiguration.to_json()

# convert the object into a dict
field_configuration_dict = field_configuration_instance.to_dict()
# create an instance of FieldConfiguration from a dict
field_configuration_from_dict = FieldConfiguration.from_dict(field_configuration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


