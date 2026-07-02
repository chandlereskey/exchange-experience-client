# UpdateOrgLevelSettings


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deletion_settings** | [**UpdateOrgLevelSettingsDeletionSettings**](UpdateOrgLevelSettingsDeletionSettings.md) |  | [optional] 

## Example

```python
from openapi_client.models.update_org_level_settings import UpdateOrgLevelSettings

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateOrgLevelSettings from a JSON string
update_org_level_settings_instance = UpdateOrgLevelSettings.from_json(json)
# print the JSON string representation of the object
print UpdateOrgLevelSettings.to_json()

# convert the object into a dict
update_org_level_settings_dict = update_org_level_settings_instance.to_dict()
# create an instance of UpdateOrgLevelSettings from a dict
update_org_level_settings_from_dict = UpdateOrgLevelSettings.from_dict(update_org_level_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


