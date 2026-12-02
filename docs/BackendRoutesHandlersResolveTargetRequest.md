# BackendRoutesHandlersResolveTargetRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **str** |  | [optional] 
**reply_user_id** | **int** |  | [optional] 
**username_arg** | **str** |  | [optional] 

## Example

```python
from florenbotsdk.models.backend_routes_handlers_resolve_target_request import BackendRoutesHandlersResolveTargetRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BackendRoutesHandlersResolveTargetRequest from a JSON string
backend_routes_handlers_resolve_target_request_instance = BackendRoutesHandlersResolveTargetRequest.from_json(json)
# print the JSON string representation of the object
print(BackendRoutesHandlersResolveTargetRequest.to_json())

# convert the object into a dict
backend_routes_handlers_resolve_target_request_dict = backend_routes_handlers_resolve_target_request_instance.to_dict()
# create an instance of BackendRoutesHandlersResolveTargetRequest from a dict
backend_routes_handlers_resolve_target_request_from_dict = BackendRoutesHandlersResolveTargetRequest.from_dict(backend_routes_handlers_resolve_target_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


