# BackendRoutesHandlersBonusRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first_name** | **str** |  | [optional] 
**user_id** | **int** |  | [optional] 
**username** | **str** |  | [optional] 

## Example

```python
from florenbotsdk.models.backend_routes_handlers_bonus_request import BackendRoutesHandlersBonusRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BackendRoutesHandlersBonusRequest from a JSON string
backend_routes_handlers_bonus_request_instance = BackendRoutesHandlersBonusRequest.from_json(json)
# print the JSON string representation of the object
print(BackendRoutesHandlersBonusRequest.to_json())

# convert the object into a dict
backend_routes_handlers_bonus_request_dict = backend_routes_handlers_bonus_request_instance.to_dict()
# create an instance of BackendRoutesHandlersBonusRequest from a dict
backend_routes_handlers_bonus_request_from_dict = BackendRoutesHandlersBonusRequest.from_dict(backend_routes_handlers_bonus_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


