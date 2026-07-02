# ServiceDependency


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**code** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**status** | **str** |  | [optional] 

## Example

```python
from openapi_client.models.service_dependency import ServiceDependency

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceDependency from a JSON string
service_dependency_instance = ServiceDependency.from_json(json)
# print the JSON string representation of the object
print ServiceDependency.to_json()

# convert the object into a dict
service_dependency_dict = service_dependency_instance.to_dict()
# create an instance of ServiceDependency from a dict
service_dependency_from_dict = ServiceDependency.from_dict(service_dependency_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


