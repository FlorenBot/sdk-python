# BackendRoutesHandlersPromoAPIResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | [optional] 
**data** | **object** |  | [optional] 
**error** | **str** |  | [optional] 
**ok** | **bool** |  | [optional] 

## Example

```python
from florenbotsdk.models.backend_routes_handlers_promo_api_response import BackendRoutesHandlersPromoAPIResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BackendRoutesHandlersPromoAPIResponse from a JSON string
backend_routes_handlers_promo_api_response_instance = BackendRoutesHandlersPromoAPIResponse.from_json(json)
# print the JSON string representation of the object
print(BackendRoutesHandlersPromoAPIResponse.to_json())

# convert the object into a dict
backend_routes_handlers_promo_api_response_dict = backend_routes_handlers_promo_api_response_instance.to_dict()
# create an instance of BackendRoutesHandlersPromoAPIResponse from a dict
backend_routes_handlers_promo_api_response_from_dict = BackendRoutesHandlersPromoAPIResponse.from_dict(backend_routes_handlers_promo_api_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


