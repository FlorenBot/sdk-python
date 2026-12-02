# BackendRoutesHandlersPromoRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **float** |  | [optional] 
**amount_int** | **int** |  | [optional] 
**chat_id** | **int** |  | [optional] 
**code** | **str** |  | [optional] 
**duration** | **str** |  | [optional] 
**first_name** | **str** |  | [optional] 
**user_id** | **int** |  | [optional] 
**username** | **str** |  | [optional] 

## Example

```python
from florenbotsdk.models.backend_routes_handlers_promo_request import BackendRoutesHandlersPromoRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BackendRoutesHandlersPromoRequest from a JSON string
backend_routes_handlers_promo_request_instance = BackendRoutesHandlersPromoRequest.from_json(json)
# print the JSON string representation of the object
print(BackendRoutesHandlersPromoRequest.to_json())

# convert the object into a dict
backend_routes_handlers_promo_request_dict = backend_routes_handlers_promo_request_instance.to_dict()
# create an instance of BackendRoutesHandlersPromoRequest from a dict
backend_routes_handlers_promo_request_from_dict = BackendRoutesHandlersPromoRequest.from_dict(backend_routes_handlers_promo_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


