# Review1


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [optional] 
**user_id** | **str** |  | [optional] 
**version** | **str** |  | [optional] 
**organization_id** | **str** |  | [optional] 
**rating** | **int** |  | [optional] 
**text** | **str** |  | [optional] 
**created_date** | **str** |  | [optional] 
**updated_date** | **str** |  | [optional] 
**comments** | [**List[ReviewCommentsInner]**](ReviewCommentsInner.md) |  | [optional] 

## Example

```python
from openapi_client.models.review1 import Review1

# TODO update the JSON string below
json = "{}"
# create an instance of Review1 from a JSON string
review1_instance = Review1.from_json(json)
# print the JSON string representation of the object
print Review1.to_json()

# convert the object into a dict
review1_dict = review1_instance.to_dict()
# create an instance of Review1 from a dict
review1_from_dict = Review1.from_dict(review1_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


