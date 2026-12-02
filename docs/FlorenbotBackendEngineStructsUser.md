# FlorenbotBackendEngineStructsUser


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**balance** | **float** | Финансовые поля (float64 для простых расчетов) | [optional] 
**clan_id** | **int** |  | [optional] 
**created_at** | **str** |  | [optional] 
**euro** | **float** |  | [optional] 
**first_name** | **str** |  | [optional] 
**floren_coin** | **float** |  | [optional] 
**id** | **int** | ID типа uint64 соответствует формату Telegram ID | [optional] 
**last_bonus_at** | **str** |  | [optional] 
**losses** | **int** |  | [optional] 
**message_count** | **int** |  | [optional] 
**negative_reputation** | **int** |  | [optional] 
**positive_reputation** | **int** |  | [optional] 
**promocode** | **str** |  | [optional] 
**status** | **int** |  | [optional] 
**updated_at** | **str** |  | [optional] 
**username** | **str** |  | [optional] 
**vip** | **int** |  | [optional] 
**vip_active_at** | **str** | Автоматические поля времени | [optional] 
**wins** | **int** |  | [optional] 

## Example

```python
from florenbotsdk.models.florenbot_backend_engine_structs_user import FlorenbotBackendEngineStructsUser

# TODO update the JSON string below
json = "{}"
# create an instance of FlorenbotBackendEngineStructsUser from a JSON string
florenbot_backend_engine_structs_user_instance = FlorenbotBackendEngineStructsUser.from_json(json)
# print the JSON string representation of the object
print(FlorenbotBackendEngineStructsUser.to_json())

# convert the object into a dict
florenbot_backend_engine_structs_user_dict = florenbot_backend_engine_structs_user_instance.to_dict()
# create an instance of FlorenbotBackendEngineStructsUser from a dict
florenbot_backend_engine_structs_user_from_dict = FlorenbotBackendEngineStructsUser.from_dict(florenbot_backend_engine_structs_user_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


