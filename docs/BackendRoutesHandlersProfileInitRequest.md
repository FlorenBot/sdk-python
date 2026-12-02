# BackendRoutesHandlersProfileInitRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first_name** | **str** |  | [optional] 
**user_id** | **int** |  | [optional] 
**username** | **str** |  | [optional] 

## Example

```python
from florenbotsdk.models.backend_routes_handlers_profile_init_request import BackendRoutesHandlersProfileInitRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BackendRoutesHandlersProfileInitRequest from a JSON string
backend_routes_handlers_profile_init_request_instance = BackendRoutesHandlersProfileInitRequest.from_json(json)
# print the JSON string representation of the object
print(BackendRoutesHandlersProfileInitRequest.to_json())

# convert the object into a dict
backend_routes_handlers_profile_init_request_dict = backend_routes_handlers_profile_init_request_instance.to_dict()
# create an instance of BackendRoutesHandlersProfileInitRequest from a dict
backend_routes_handlers_profile_init_request_from_dict = BackendRoutesHandlersProfileInitRequest.from_dict(backend_routes_handlers_profile_init_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


