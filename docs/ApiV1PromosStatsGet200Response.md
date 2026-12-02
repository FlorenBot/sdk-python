# ApiV1PromosStatsGet200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | [optional] 
**data** | **Dict[str, List[BackendRoutesHandlersPromoStatItem]]** |  | [optional] 
**error** | **str** |  | [optional] 
**ok** | **bool** |  | [optional] 

## Example

```python
from florenbotsdk.models.api_v1_promos_stats_get200_response import ApiV1PromosStatsGet200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ApiV1PromosStatsGet200Response from a JSON string
api_v1_promos_stats_get200_response_instance = ApiV1PromosStatsGet200Response.from_json(json)
# print the JSON string representation of the object
print(ApiV1PromosStatsGet200Response.to_json())

# convert the object into a dict
api_v1_promos_stats_get200_response_dict = api_v1_promos_stats_get200_response_instance.to_dict()
# create an instance of ApiV1PromosStatsGet200Response from a dict
api_v1_promos_stats_get200_response_from_dict = ApiV1PromosStatsGet200Response.from_dict(api_v1_promos_stats_get200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


