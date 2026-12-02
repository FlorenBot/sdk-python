# BackendRoutesHandlersModerAPIResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | [optional] 
**data** | **object** |  | [optional] 
**error** | **str** |  | [optional] 
**ok** | **bool** |  | [optional] 

## Example

```python
from florenbotsdk.models.backend_routes_handlers_moder_api_response import BackendRoutesHandlersModerAPIResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BackendRoutesHandlersModerAPIResponse from a JSON string
backend_routes_handlers_moder_api_response_instance = BackendRoutesHandlersModerAPIResponse.from_json(json)
# print the JSON string representation of the object
print(BackendRoutesHandlersModerAPIResponse.to_json())

# convert the object into a dict
backend_routes_handlers_moder_api_response_dict = backend_routes_handlers_moder_api_response_instance.to_dict()
# create an instance of BackendRoutesHandlersModerAPIResponse from a dict
backend_routes_handlers_moder_api_response_from_dict = BackendRoutesHandlersModerAPIResponse.from_dict(backend_routes_handlers_moder_api_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


