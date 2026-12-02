# BackendRoutesHandlersStandardAPIResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | [optional] 
**data** | [**BackendRoutesHandlersStandardDataPayload**](BackendRoutesHandlersStandardDataPayload.md) |  | [optional] 
**error** | **str** |  | [optional] 
**ok** | **bool** |  | [optional] 

## Example

```python
from florenbotsdk.models.backend_routes_handlers_standard_api_response import BackendRoutesHandlersStandardAPIResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BackendRoutesHandlersStandardAPIResponse from a JSON string
backend_routes_handlers_standard_api_response_instance = BackendRoutesHandlersStandardAPIResponse.from_json(json)
# print the JSON string representation of the object
print(BackendRoutesHandlersStandardAPIResponse.to_json())

# convert the object into a dict
backend_routes_handlers_standard_api_response_dict = backend_routes_handlers_standard_api_response_instance.to_dict()
# create an instance of BackendRoutesHandlersStandardAPIResponse from a dict
backend_routes_handlers_standard_api_response_from_dict = BackendRoutesHandlersStandardAPIResponse.from_dict(backend_routes_handlers_standard_api_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


