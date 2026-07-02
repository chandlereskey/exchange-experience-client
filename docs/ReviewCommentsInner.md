# ReviewCommentsInner


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [optional] 
**user_id** | **str** |  | [optional] 
**comment** | **str** |  | [optional] 
**created_date** | **str** |  | [optional] 
**updated_date** | **str** |  | [optional] 

## Example

```python
from openapi_client.models.review_comments_inner import ReviewCommentsInner

# TODO update the JSON string below
json = "{}"
# create an instance of ReviewCommentsInner from a JSON string
review_comments_inner_instance = ReviewCommentsInner.from_json(json)
# print the JSON string representation of the object
print ReviewCommentsInner.to_json()

# convert the object into a dict
review_comments_inner_dict = review_comments_inner_instance.to_dict()
# create an instance of ReviewCommentsInner from a dict
review_comments_inner_from_dict = ReviewCommentsInner.from_dict(review_comments_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


