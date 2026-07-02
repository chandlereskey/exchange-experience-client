# PatchAsset


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**description** | **str** |  | 
**contact_name** | **str** |  | 
**contact_email** | **str** |  | 

## Example

```python
from openapi_client.models.patch_asset import PatchAsset

# TODO update the JSON string below
json = "{}"
# create an instance of PatchAsset from a JSON string
patch_asset_instance = PatchAsset.from_json(json)
# print the JSON string representation of the object
print PatchAsset.to_json()

# convert the object into a dict
patch_asset_dict = patch_asset_instance.to_dict()
# create an instance of PatchAsset from a dict
patch_asset_from_dict = PatchAsset.from_dict(patch_asset_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


