# UpdateOrgLevelSettingsDeletionSettings


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hard_deletion_enabled** | **object** |  | [optional] 
**asset_role_assignment_settings** | **object** |  | [optional] 

## Example

```python
from openapi_client.models.update_org_level_settings_deletion_settings import UpdateOrgLevelSettingsDeletionSettings

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateOrgLevelSettingsDeletionSettings from a JSON string
update_org_level_settings_deletion_settings_instance = UpdateOrgLevelSettingsDeletionSettings.from_json(json)
# print the JSON string representation of the object
print UpdateOrgLevelSettingsDeletionSettings.to_json()

# convert the object into a dict
update_org_level_settings_deletion_settings_dict = update_org_level_settings_deletion_settings_instance.to_dict()
# create an instance of UpdateOrgLevelSettingsDeletionSettings from a dict
update_org_level_settings_deletion_settings_from_dict = UpdateOrgLevelSettingsDeletionSettings.from_dict(update_org_level_settings_deletion_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


