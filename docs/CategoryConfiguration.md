# CategoryConfiguration


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**display_name** | **str** |  | [optional] 
**tag_key** | **str** | The tag key, should be a kebab cased string | [optional] 
**asset_type_restrictions** | **List[str]** |  | [optional] 
**accepted_values** | **List[str]** |  | [optional] 

## Example

```python
from openapi_client.models.category_configuration import CategoryConfiguration

# TODO update the JSON string below
json = "{}"
# create an instance of CategoryConfiguration from a JSON string
category_configuration_instance = CategoryConfiguration.from_json(json)
# print the JSON string representation of the object
print CategoryConfiguration.to_json()

# convert the object into a dict
category_configuration_dict = category_configuration_instance.to_dict()
# create an instance of CategoryConfiguration from a dict
category_configuration_from_dict = CategoryConfiguration.from_dict(category_configuration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


