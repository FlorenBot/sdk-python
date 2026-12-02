# BackendRoutesHandlersPrepareMuteRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**duration_str** | **str** |  | [optional] 
**reason** | **str** |  | [optional] 
**reply_user_id** | **int** |  | [optional] 
**username_arg** | **str** |  | [optional] 

## Example

```python
from florenbotsdk.models.backend_routes_handlers_prepare_mute_request import BackendRoutesHandlersPrepareMuteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BackendRoutesHandlersPrepareMuteRequest from a JSON string
backend_routes_handlers_prepare_mute_request_instance = BackendRoutesHandlersPrepareMuteRequest.from_json(json)
# print the JSON string representation of the object
print(BackendRoutesHandlersPrepareMuteRequest.to_json())

# convert the object into a dict
backend_routes_handlers_prepare_mute_request_dict = backend_routes_handlers_prepare_mute_request_instance.to_dict()
# create an instance of BackendRoutesHandlersPrepareMuteRequest from a dict
backend_routes_handlers_prepare_mute_request_from_dict = BackendRoutesHandlersPrepareMuteRequest.from_dict(backend_routes_handlers_prepare_mute_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


