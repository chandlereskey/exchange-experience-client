# PortalPages


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**draft_status** | **str** |  | [optional] 
**pages** | [**List[Page]**](Page.md) |  | [optional] 

## Example

```python
from openapi_client.models.portal_pages import PortalPages

# TODO update the JSON string below
json = "{}"
# create an instance of PortalPages from a JSON string
portal_pages_instance = PortalPages.from_json(json)
# print the JSON string representation of the object
print PortalPages.to_json()

# convert the object into a dict
portal_pages_dict = portal_pages_instance.to_dict()
# create an instance of PortalPages from a dict
portal_pages_from_dict = PortalPages.from_dict(portal_pages_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


