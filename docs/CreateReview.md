# CreateReview


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rating** | **int** |  | 
**text** | **str** |  | 
**title** | **str** |  | [optional] 

## Example

```python
from openapi_client.models.create_review import CreateReview

# TODO update the JSON string below
json = "{}"
# create an instance of CreateReview from a JSON string
create_review_instance = CreateReview.from_json(json)
# print the JSON string representation of the object
print CreateReview.to_json()

# convert the object into a dict
create_review_dict = create_review_instance.to_dict()
# create an instance of CreateReview from a dict
create_review_from_dict = CreateReview.from_dict(create_review_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


