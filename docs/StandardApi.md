# florenbotsdk.StandardApi

All URIs are relative to *http://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**api_v1_standard_balance_get**](StandardApi.md#api_v1_standard_balance_get) | **GET** /api/v1/standard/balance | Баланс пользователя
[**api_v1_standard_bonus_post**](StandardApi.md#api_v1_standard_bonus_post) | **POST** /api/v1/standard/bonus | Ежедневный бонус
[**api_v1_standard_help_context_get**](StandardApi.md#api_v1_standard_help_context_get) | **GET** /api/v1/standard/help-context | Контекст ролей для /help
[**api_v1_standard_profile_get**](StandardApi.md#api_v1_standard_profile_get) | **GET** /api/v1/standard/profile | Профиль пользователя
[**api_v1_standard_profile_init_post**](StandardApi.md#api_v1_standard_profile_init_post) | **POST** /api/v1/standard/profile/init | Инициализация профиля в ЛС
[**api_v1_standard_start_group_post**](StandardApi.md#api_v1_standard_start_group_post) | **POST** /api/v1/standard/start/group | Регистрация группового чата
[**api_v1_standard_top_balance_get**](StandardApi.md#api_v1_standard_top_balance_get) | **GET** /api/v1/standard/top/balance | Топ по балансу
[**api_v1_standard_top_messages_get**](StandardApi.md#api_v1_standard_top_messages_get) | **GET** /api/v1/standard/top/messages | Топ по сообщениям
[**api_v1_standard_vip_post**](StandardApi.md#api_v1_standard_vip_post) | **POST** /api/v1/standard/vip | Выдача или проверка VIP-статуса


# **api_v1_standard_balance_get**
> BackendRoutesHandlersStandardAPIResponse api_v1_standard_balance_get(user_id)

Баланс пользователя

Возвращает текущий баланс пользователя напрямую из БД

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_standard_api_response import BackendRoutesHandlersStandardAPIResponse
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
    api_instance = florenbotsdk.StandardApi(api_client)
    user_id = 56 # int | ID пользователя

    try:
        # Баланс пользователя
        api_response = api_instance.api_v1_standard_balance_get(user_id)
        print("The response of StandardApi->api_v1_standard_balance_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StandardApi->api_v1_standard_balance_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **int**| ID пользователя | 

### Return type

[**BackendRoutesHandlersStandardAPIResponse**](BackendRoutesHandlersStandardAPIResponse.md)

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
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_standard_bonus_post**
> BackendRoutesHandlersStandardAPIResponse api_v1_standard_bonus_post(request)

Ежедневный бонус

Начисляет ежедневный бонус пользователю или возвращает оставшееся время ожидания

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_bonus_request import BackendRoutesHandlersBonusRequest
from florenbotsdk.models.backend_routes_handlers_standard_api_response import BackendRoutesHandlersStandardAPIResponse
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
    api_instance = florenbotsdk.StandardApi(api_client)
    request = florenbotsdk.BackendRoutesHandlersBonusRequest() # BackendRoutesHandlersBonusRequest | Данные пользователя

    try:
        # Ежедневный бонус
        api_response = api_instance.api_v1_standard_bonus_post(request)
        print("The response of StandardApi->api_v1_standard_bonus_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StandardApi->api_v1_standard_bonus_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersBonusRequest**](BackendRoutesHandlersBonusRequest.md)| Данные пользователя | 

### Return type

[**BackendRoutesHandlersStandardAPIResponse**](BackendRoutesHandlersStandardAPIResponse.md)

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

# **api_v1_standard_help_context_get**
> BackendRoutesHandlersStandardAPIResponse api_v1_standard_help_context_get(user_id, chat_id)

Контекст ролей для /help

Возвращает роль пользователя и флаги прав для формирования меню команд

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_standard_api_response import BackendRoutesHandlersStandardAPIResponse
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
    api_instance = florenbotsdk.StandardApi(api_client)
    user_id = 56 # int | ID пользователя
    chat_id = 56 # int | ID чата

    try:
        # Контекст ролей для /help
        api_response = api_instance.api_v1_standard_help_context_get(user_id, chat_id)
        print("The response of StandardApi->api_v1_standard_help_context_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StandardApi->api_v1_standard_help_context_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **int**| ID пользователя | 
 **chat_id** | **int**| ID чата | 

### Return type

[**BackendRoutesHandlersStandardAPIResponse**](BackendRoutesHandlersStandardAPIResponse.md)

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

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_standard_profile_get**
> BackendRoutesHandlersStandardAPIResponse api_v1_standard_profile_get(user_id, chat_id=chat_id, chat_type=chat_type, username=username, first_name=first_name)

Профиль пользователя

Возвращает подробный профиль пользователя и данные чата из БД

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_standard_api_response import BackendRoutesHandlersStandardAPIResponse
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
    api_instance = florenbotsdk.StandardApi(api_client)
    user_id = 56 # int | ID пользователя
    chat_id = 56 # int | ID чата (optional)
    chat_type = 'chat_type_example' # str | Тип чата (optional)
    username = 'username_example' # str | Username пользователя (optional)
    first_name = 'first_name_example' # str | Имя пользователя (optional)

    try:
        # Профиль пользователя
        api_response = api_instance.api_v1_standard_profile_get(user_id, chat_id=chat_id, chat_type=chat_type, username=username, first_name=first_name)
        print("The response of StandardApi->api_v1_standard_profile_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StandardApi->api_v1_standard_profile_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **int**| ID пользователя | 
 **chat_id** | **int**| ID чата | [optional] 
 **chat_type** | **str**| Тип чата | [optional] 
 **username** | **str**| Username пользователя | [optional] 
 **first_name** | **str**| Имя пользователя | [optional] 

### Return type

[**BackendRoutesHandlersStandardAPIResponse**](BackendRoutesHandlersStandardAPIResponse.md)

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
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_standard_profile_init_post**
> BackendRoutesHandlersStandardAPIResponse api_v1_standard_profile_init_post(request)

Инициализация профиля в ЛС

Создаёт или возвращает профиль пользователя при старте в личных сообщениях

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_profile_init_request import BackendRoutesHandlersProfileInitRequest
from florenbotsdk.models.backend_routes_handlers_standard_api_response import BackendRoutesHandlersStandardAPIResponse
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
    api_instance = florenbotsdk.StandardApi(api_client)
    request = florenbotsdk.BackendRoutesHandlersProfileInitRequest() # BackendRoutesHandlersProfileInitRequest | Данные пользователя

    try:
        # Инициализация профиля в ЛС
        api_response = api_instance.api_v1_standard_profile_init_post(request)
        print("The response of StandardApi->api_v1_standard_profile_init_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StandardApi->api_v1_standard_profile_init_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersProfileInitRequest**](BackendRoutesHandlersProfileInitRequest.md)| Данные пользователя | 

### Return type

[**BackendRoutesHandlersStandardAPIResponse**](BackendRoutesHandlersStandardAPIResponse.md)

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
**401** | Unauthorized |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_standard_start_group_post**
> BackendRoutesHandlersStandardAPIResponse api_v1_standard_start_group_post(request)

Регистрация группового чата

Инициализирует чат и роли при вызове /start в группе или супергруппе

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_standard_api_response import BackendRoutesHandlersStandardAPIResponse
from florenbotsdk.models.backend_routes_handlers_start_group_request import BackendRoutesHandlersStartGroupRequest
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
    api_instance = florenbotsdk.StandardApi(api_client)
    request = florenbotsdk.BackendRoutesHandlersStartGroupRequest() # BackendRoutesHandlersStartGroupRequest | Данные пользователя и чата

    try:
        # Регистрация группового чата
        api_response = api_instance.api_v1_standard_start_group_post(request)
        print("The response of StandardApi->api_v1_standard_start_group_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StandardApi->api_v1_standard_start_group_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersStartGroupRequest**](BackendRoutesHandlersStartGroupRequest.md)| Данные пользователя и чата | 

### Return type

[**BackendRoutesHandlersStandardAPIResponse**](BackendRoutesHandlersStandardAPIResponse.md)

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

# **api_v1_standard_top_balance_get**
> BackendRoutesHandlersStandardAPIResponse api_v1_standard_top_balance_get(limit=limit)

Топ по балансу

Возвращает список пользователей с наибольшим балансом

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_standard_api_response import BackendRoutesHandlersStandardAPIResponse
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
    api_instance = florenbotsdk.StandardApi(api_client)
    limit = 10 # int | Лимит записей (optional) (default to 10)

    try:
        # Топ по балансу
        api_response = api_instance.api_v1_standard_top_balance_get(limit=limit)
        print("The response of StandardApi->api_v1_standard_top_balance_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StandardApi->api_v1_standard_top_balance_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| Лимит записей | [optional] [default to 10]

### Return type

[**BackendRoutesHandlersStandardAPIResponse**](BackendRoutesHandlersStandardAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_standard_top_messages_get**
> BackendRoutesHandlersStandardAPIResponse api_v1_standard_top_messages_get(limit=limit)

Топ по сообщениям

Возвращает список пользователей по количеству сообщений

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_standard_api_response import BackendRoutesHandlersStandardAPIResponse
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
    api_instance = florenbotsdk.StandardApi(api_client)
    limit = 10 # int | Лимит записей (optional) (default to 10)

    try:
        # Топ по сообщениям
        api_response = api_instance.api_v1_standard_top_messages_get(limit=limit)
        print("The response of StandardApi->api_v1_standard_top_messages_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StandardApi->api_v1_standard_top_messages_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| Лимит записей | [optional] [default to 10]

### Return type

[**BackendRoutesHandlersStandardAPIResponse**](BackendRoutesHandlersStandardAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_standard_vip_post**
> BackendRoutesHandlersStandardAPIResponse api_v1_standard_vip_post(request)

Выдача или проверка VIP-статуса

Активирует VIP-статус для пользователя или сообщает, что он уже активен

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_standard_api_response import BackendRoutesHandlersStandardAPIResponse
from florenbotsdk.models.backend_routes_handlers_vip_request import BackendRoutesHandlersVipRequest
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
    api_instance = florenbotsdk.StandardApi(api_client)
    request = florenbotsdk.BackendRoutesHandlersVipRequest() # BackendRoutesHandlersVipRequest | ID пользователя

    try:
        # Выдача или проверка VIP-статуса
        api_response = api_instance.api_v1_standard_vip_post(request)
        print("The response of StandardApi->api_v1_standard_vip_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StandardApi->api_v1_standard_vip_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersVipRequest**](BackendRoutesHandlersVipRequest.md)| ID пользователя | 

### Return type

[**BackendRoutesHandlersStandardAPIResponse**](BackendRoutesHandlersStandardAPIResponse.md)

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

