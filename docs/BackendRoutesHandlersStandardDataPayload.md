# BackendRoutesHandlersStandardDataPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bonus_amount** | **int** |  | [optional] 
**chat_title** | **str** |  | [optional] 
**is_admin** | **bool** |  | [optional] 
**is_creator** | **bool** |  | [optional] 
**is_creator_in_chat** | **bool** |  | [optional] 
**is_owner_or_creator** | **bool** |  | [optional] 
**is_vip** | **bool** |  | [optional] 
**new_balance** | **float** |  | [optional] 
**profile** | [**FlorenbotBackendEngineStructsUser**](FlorenbotBackendEngineStructsUser.md) |  | [optional] 
**remaining_hours** | **float** |  | [optional] 
**role_display** | **str** |  | [optional] 
**role_name** | **str** |  | [optional] 
**role_short** | **str** |  | [optional] 
**users** | [**List[FlorenbotBackendEngineStructsUser]**](FlorenbotBackendEngineStructsUser.md) |  | [optional] 

## Example

```python
from florenbotsdk.models.backend_routes_handlers_standard_data_payload import BackendRoutesHandlersStandardDataPayload

# TODO update the JSON string below
json = "{}"
# create an instance of BackendRoutesHandlersStandardDataPayload from a JSON string
backend_routes_handlers_standard_data_payload_instance = BackendRoutesHandlersStandardDataPayload.from_json(json)
# print the JSON string representation of the object
print(BackendRoutesHandlersStandardDataPayload.to_json())

# convert the object into a dict
backend_routes_handlers_standard_data_payload_dict = backend_routes_handlers_standard_data_payload_instance.to_dict()
# create an instance of BackendRoutesHandlersStandardDataPayload from a dict
backend_routes_handlers_standard_data_payload_from_dict = BackendRoutesHandlersStandardDataPayload.from_dict(backend_routes_handlers_standard_data_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


