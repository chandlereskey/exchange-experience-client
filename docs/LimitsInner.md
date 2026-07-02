# LimitsInner


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**maximum_requests** | **int** |  | [optional] 
**time_period_in_milliseconds** | **int** |  | [optional] 

## Example

```python
from openapi_client.models.limits_inner import LimitsInner

# TODO update the JSON string below
json = "{}"
# create an instance of LimitsInner from a JSON string
limits_inner_instance = LimitsInner.from_json(json)
# print the JSON string representation of the object
print LimitsInner.to_json()

# convert the object into a dict
limits_inner_dict = limits_inner_instance.to_dict()
# create an instance of LimitsInner from a dict
limits_inner_from_dict = LimitsInner.from_dict(limits_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


