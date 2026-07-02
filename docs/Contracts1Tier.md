# Contracts1Tier


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**limits** | [**List[TierLimitsInner]**](TierLimitsInner.md) |  | [optional] 
**status** | **str** |  | [optional] 

## Example

```python
from openapi_client.models.contracts1_tier import Contracts1Tier

# TODO update the JSON string below
json = "{}"
# create an instance of Contracts1Tier from a JSON string
contracts1_tier_instance = Contracts1Tier.from_json(json)
# print the JSON string representation of the object
print Contracts1Tier.to_json()

# convert the object into a dict
contracts1_tier_dict = contracts1_tier_instance.to_dict()
# create an instance of Contracts1Tier from a dict
contracts1_tier_from_dict = Contracts1Tier.from_dict(contracts1_tier_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


