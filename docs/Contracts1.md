# Contracts1


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**status** | **str** |  | [optional] 
**tier** | [**Contracts1Tier**](Contracts1Tier.md) |  | [optional] 

## Example

```python
from openapi_client.models.contracts1 import Contracts1

# TODO update the JSON string below
json = "{}"
# create an instance of Contracts1 from a JSON string
contracts1_instance = Contracts1.from_json(json)
# print the JSON string representation of the object
print Contracts1.to_json()

# convert the object into a dict
contracts1_dict = contracts1_instance.to_dict()
# create an instance of Contracts1 from a dict
contracts1_from_dict = Contracts1.from_dict(contracts1_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


