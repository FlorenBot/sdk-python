# florenbotsdk.ModersApi

All URIs are relative to *http://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**api_v1_moders_delete_check_get**](ModersApi.md#api_v1_moders_delete_check_get) | **GET** /api/v1/moders/delete-check | Проверка прав и данных для удаления сообщения
[**api_v1_moders_mute_prepare_post**](ModersApi.md#api_v1_moders_mute_prepare_post) | **POST** /api/v1/moders/mute/prepare | Подготовка параметров мута
[**api_v1_moders_resolve_target_post**](ModersApi.md#api_v1_moders_resolve_target_post) | **POST** /api/v1/moders/resolve-target | Определение целевого пользователя для модерации


# **api_v1_moders_delete_check_get**
> BackendRoutesHandlersModerAPIResponse api_v1_moders_delete_check_get(user_id, chat_id)

Проверка прав и данных для удаления сообщения

Проверяет корректность user_id и chat_id, а также наличие пользователя и чата в БД

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_moder_api_response import BackendRoutesHandlersModerAPIResponse
from florenbotsdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost:8080
# See configuration.py for a list of all supported configuration parameters.
configuration = florenbotsdk.Configuration(
    host = "http://localhost:8080"
)


# Enter a context with an instance of the API client
with florenbotsdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = florenbotsdk.ModersApi(api_client)
    user_id = 56 # int | ID пользователя
    chat_id = 56 # int | ID чата

    try:
        # Проверка прав и данных для удаления сообщения
        api_response = api_instance.api_v1_moders_delete_check_get(user_id, chat_id)
        print("The response of ModersApi->api_v1_moders_delete_check_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ModersApi->api_v1_moders_delete_check_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **int**| ID пользователя | 
 **chat_id** | **int**| ID чата | 

### Return type

[**BackendRoutesHandlersModerAPIResponse**](BackendRoutesHandlersModerAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**404** | Not Found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_moders_mute_prepare_post**
> BackendRoutesHandlersModerAPIResponse api_v1_moders_mute_prepare_post(request)

Подготовка параметров мута

Вычисляет timestamp окончания мута (until_date) и отображаемое имя пользователя

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_moder_api_response import BackendRoutesHandlersModerAPIResponse
from florenbotsdk.models.backend_routes_handlers_prepare_mute_request import BackendRoutesHandlersPrepareMuteRequest
from florenbotsdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost:8080
# See configuration.py for a list of all supported configuration parameters.
configuration = florenbotsdk.Configuration(
    host = "http://localhost:8080"
)


# Enter a context with an instance of the API client
with florenbotsdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = florenbotsdk.ModersApi(api_client)
    request = florenbotsdk.BackendRoutesHandlersPrepareMuteRequest() # BackendRoutesHandlersPrepareMuteRequest | Параметры мута

    try:
        # Подготовка параметров мута
        api_response = api_instance.api_v1_moders_mute_prepare_post(request)
        print("The response of ModersApi->api_v1_moders_mute_prepare_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ModersApi->api_v1_moders_mute_prepare_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersPrepareMuteRequest**](BackendRoutesHandlersPrepareMuteRequest.md)| Параметры мута | 

### Return type

[**BackendRoutesHandlersModerAPIResponse**](BackendRoutesHandlersModerAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_moders_resolve_target_post**
> BackendRoutesHandlersModerAPIResponse api_v1_moders_resolve_target_post(request)

Определение целевого пользователя для модерации

Разрешает ID пользователя по reply_user_id или username_arg и возвращает данные профиля из БД

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_moder_api_response import BackendRoutesHandlersModerAPIResponse
from florenbotsdk.models.backend_routes_handlers_resolve_target_request import BackendRoutesHandlersResolveTargetRequest
from florenbotsdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost:8080
# See configuration.py for a list of all supported configuration parameters.
configuration = florenbotsdk.Configuration(
    host = "http://localhost:8080"
)


# Enter a context with an instance of the API client
with florenbotsdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = florenbotsdk.ModersApi(api_client)
    request = florenbotsdk.BackendRoutesHandlersResolveTargetRequest() # BackendRoutesHandlersResolveTargetRequest | Параметры поиска пользователя

    try:
        # Определение целевого пользователя для модерации
        api_response = api_instance.api_v1_moders_resolve_target_post(request)
        print("The response of ModersApi->api_v1_moders_resolve_target_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ModersApi->api_v1_moders_resolve_target_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersResolveTargetRequest**](BackendRoutesHandlersResolveTargetRequest.md)| Параметры поиска пользователя | 

### Return type

[**BackendRoutesHandlersModerAPIResponse**](BackendRoutesHandlersModerAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**404** | Not Found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

