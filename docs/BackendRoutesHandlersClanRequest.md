# BackendRoutesHandlersClanRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**chat_type** | **str** |  | [optional] 
**code** | **str** |  | [optional] 
**duration** | **str** |  | [optional] 
**first_name** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**reason** | **str** |  | [optional] 
**target_id** | **int** |  | [optional] 
**user_id** | **int** |  | [optional] 
**username** | **str** |  | [optional] 

## Example

```python
from florenbotsdk.models.backend_routes_handlers_clan_request import BackendRoutesHandlersClanRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BackendRoutesHandlersClanRequest from a JSON string
backend_routes_handlers_clan_request_instance = BackendRoutesHandlersClanRequest.from_json(json)
# print the JSON string representation of the object
print(BackendRoutesHandlersClanRequest.to_json())

# convert the object into a dict
backend_routes_handlers_clan_request_dict = backend_routes_handlers_clan_request_instance.to_dict()
# create an instance of BackendRoutesHandlersClanRequest from a dict
backend_routes_handlers_clan_request_from_dict = BackendRoutesHandlersClanRequest.from_dict(backend_routes_handlers_clan_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


