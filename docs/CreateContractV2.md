# CreateContractV2


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accepted_terms** | **bool** |  | 
**instance_type** | **str** |  | 
**environment_id** | **str** |  | [optional] 
**requested_tier_id** | **int** |  | [optional] 
**organization_id** | **str** |  | 
**group_id** | **str** |  | 
**asset_id** | **str** |  | 
**version** | **str** |  | 
**version_group** | **str** |  | 
**api_id** | **str** |  | 
**api_group_instance_id** | **int** |  | 

## Example

```python
from openapi_client.models.create_contract_v2 import CreateContractV2

# TODO update the JSON string below
json = "{}"
# create an instance of CreateContractV2 from a JSON string
create_contract_v2_instance = CreateContractV2.from_json(json)
# print the JSON string representation of the object
print CreateContractV2.to_json()

# convert the object into a dict
create_contract_v2_dict = create_contract_v2_instance.to_dict()
# create an instance of CreateContractV2 from a dict
create_contract_v2_from_dict = CreateContractV2.from_dict(create_contract_v2_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


