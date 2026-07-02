# RequestedTier


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**limits** | [**List[LimitsInner]**](LimitsInner.md) |  | [optional] 

## Example

```python
from openapi_client.models.requested_tier import RequestedTier

# TODO update the JSON string below
json = "{}"
# create an instance of RequestedTier from a JSON string
requested_tier_instance = RequestedTier.from_json(json)
# print the JSON string representation of the object
print RequestedTier.to_json()

# convert the object into a dict
requested_tier_dict = requested_tier_instance.to_dict()
# create an instance of RequestedTier from a dict
requested_tier_from_dict = RequestedTier.from_dict(requested_tier_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


