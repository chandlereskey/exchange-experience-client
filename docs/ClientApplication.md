# ClientApplication


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**master_organization_id** | **str** |  | [optional] 
**id** | **int** |  | [optional] 
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**grant_types** | **List[str]** |  | [optional] 
**redirect_uri** | **List[str]** |  | [optional] 
**contract** | [**Contracts1**](Contracts1.md) |  | [optional] 

## Example

```python
from openapi_client.models.client_application import ClientApplication

# TODO update the JSON string below
json = "{}"
# create an instance of ClientApplication from a JSON string
client_application_instance = ClientApplication.from_json(json)
# print the JSON string representation of the object
print ClientApplication.to_json()

# convert the object into a dict
client_application_dict = client_application_instance.to_dict()
# create an instance of ClientApplication from a dict
client_application_from_dict = ClientApplication.from_dict(client_application_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


