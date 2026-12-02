# BackendRoutesHandlersStartGroupRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**chat_id** | **int** |  | [optional] 
**chat_title** | **str** |  | [optional] 
**first_name** | **str** |  | [optional] 
**user_id** | **int** |  | [optional] 
**username** | **str** |  | [optional] 

## Example

```python
from florenbotsdk.models.backend_routes_handlers_start_group_request import BackendRoutesHandlersStartGroupRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BackendRoutesHandlersStartGroupRequest from a JSON string
backend_routes_handlers_start_group_request_instance = BackendRoutesHandlersStartGroupRequest.from_json(json)
# print the JSON string representation of the object
print(BackendRoutesHandlersStartGroupRequest.to_json())

# convert the object into a dict
backend_routes_handlers_start_group_request_dict = backend_routes_handlers_start_group_request_instance.to_dict()
# create an instance of BackendRoutesHandlersStartGroupRequest from a dict
backend_routes_handlers_start_group_request_from_dict = BackendRoutesHandlersStartGroupRequest.from_dict(backend_routes_handlers_start_group_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


