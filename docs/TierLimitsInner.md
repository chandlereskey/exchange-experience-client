# TierLimitsInner


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**time_period_in_milliseconds** | **int** |  | [optional] 
**maximum_requests** | **int** |  | [optional] 

## Example

```python
from openapi_client.models.tier_limits_inner import TierLimitsInner

# TODO update the JSON string below
json = "{}"
# create an instance of TierLimitsInner from a JSON string
tier_limits_inner_instance = TierLimitsInner.from_json(json)
# print the JSON string representation of the object
print TierLimitsInner.to_json()

# convert the object into a dict
tier_limits_inner_dict = tier_limits_inner_instance.to_dict()
# create an instance of TierLimitsInner from a dict
tier_limits_inner_from_dict = TierLimitsInner.from_dict(tier_limits_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


