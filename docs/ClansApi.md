# florenbotsdk.ClansApi

All URIs are relative to *http://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**api_v1_clans_get**](ClansApi.md#api_v1_clans_get) | **GET** /api/v1/clans | Список всех кланов
[**api_v1_clans_join_post**](ClansApi.md#api_v1_clans_join_post) | **POST** /api/v1/clans/join | Вступление в клан по инвайт-коду
[**api_v1_clans_leave_post**](ClansApi.md#api_v1_clans_leave_post) | **POST** /api/v1/clans/leave | Выход из клана
[**api_v1_clans_me_ban_post**](ClansApi.md#api_v1_clans_me_ban_post) | **POST** /api/v1/clans/me/ban | Блокировка участника в клане
[**api_v1_clans_me_delete**](ClansApi.md#api_v1_clans_me_delete) | **DELETE** /api/v1/clans/me | Удаление своего клана
[**api_v1_clans_me_get**](ClansApi.md#api_v1_clans_me_get) | **GET** /api/v1/clans/me | Текущий клан пользователя
[**api_v1_clans_me_invite_code_delete**](ClansApi.md#api_v1_clans_me_invite_code_delete) | **DELETE** /api/v1/clans/me/invite-code | Удаление инвайт-кода клана
[**api_v1_clans_me_invite_code_expire_delete**](ClansApi.md#api_v1_clans_me_invite_code_expire_delete) | **DELETE** /api/v1/clans/me/invite-code/expire | Удаление срока действия инвайт-кода
[**api_v1_clans_me_invite_code_expire_post**](ClansApi.md#api_v1_clans_me_invite_code_expire_post) | **POST** /api/v1/clans/me/invite-code/expire | Установка срока действия инвайт-кода
[**api_v1_clans_me_invite_code_get**](ClansApi.md#api_v1_clans_me_invite_code_get) | **GET** /api/v1/clans/me/invite-code | Получение инвайт-кода клана
[**api_v1_clans_me_invite_code_post**](ClansApi.md#api_v1_clans_me_invite_code_post) | **POST** /api/v1/clans/me/invite-code | Создание инвайт-кода клана
[**api_v1_clans_me_invite_code_revoke_post**](ClansApi.md#api_v1_clans_me_invite_code_revoke_post) | **POST** /api/v1/clans/me/invite-code/revoke | Перевыпуск инвайт-кода клана
[**api_v1_clans_me_kick_post**](ClansApi.md#api_v1_clans_me_kick_post) | **POST** /api/v1/clans/me/kick | Исключение участника из клана
[**api_v1_clans_me_members_get**](ClansApi.md#api_v1_clans_me_members_get) | **GET** /api/v1/clans/me/members | Участники клана
[**api_v1_clans_me_role_get**](ClansApi.md#api_v1_clans_me_role_get) | **GET** /api/v1/clans/me/role | Роль пользователя в клане
[**api_v1_clans_post**](ClansApi.md#api_v1_clans_post) | **POST** /api/v1/clans | Создание клана


# **api_v1_clans_get**
> BackendRoutesHandlersClanAPIResponse api_v1_clans_get()

Список всех кланов

Возвращает список всех зарегистрированных кланов

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_clan_api_response import BackendRoutesHandlersClanAPIResponse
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
    api_instance = florenbotsdk.ClansApi(api_client)

    try:
        # Список всех кланов
        api_response = api_instance.api_v1_clans_get()
        print("The response of ClansApi->api_v1_clans_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClansApi->api_v1_clans_get: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_clans_join_post**
> BackendRoutesHandlersClanAPIResponse api_v1_clans_join_post(request)

Вступление в клан по инвайт-коду

Добавляет пользователя в клан по коду приглашения (только вне групповых чатов)

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_clan_api_response import BackendRoutesHandlersClanAPIResponse
from florenbotsdk.models.backend_routes_handlers_clan_request import BackendRoutesHandlersClanRequest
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
    api_instance = florenbotsdk.ClansApi(api_client)
    request = florenbotsdk.BackendRoutesHandlersClanRequest() # BackendRoutesHandlersClanRequest | Данные для вступления в клан

    try:
        # Вступление в клан по инвайт-коду
        api_response = api_instance.api_v1_clans_join_post(request)
        print("The response of ClansApi->api_v1_clans_join_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClansApi->api_v1_clans_join_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersClanRequest**](BackendRoutesHandlersClanRequest.md)| Данные для вступления в клан | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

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
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_clans_leave_post**
> BackendRoutesHandlersClanAPIResponse api_v1_clans_leave_post(request)

Выход из клана

Позволяет участнику (кроме владельца) выйти из текущего клана

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_clan_api_response import BackendRoutesHandlersClanAPIResponse
from florenbotsdk.models.backend_routes_handlers_clan_request import BackendRoutesHandlersClanRequest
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
    api_instance = florenbotsdk.ClansApi(api_client)
    request = florenbotsdk.BackendRoutesHandlersClanRequest() # BackendRoutesHandlersClanRequest | ID пользователя

    try:
        # Выход из клана
        api_response = api_instance.api_v1_clans_leave_post(request)
        print("The response of ClansApi->api_v1_clans_leave_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClansApi->api_v1_clans_leave_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersClanRequest**](BackendRoutesHandlersClanRequest.md)| ID пользователя | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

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
**409** | Conflict |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_clans_me_ban_post**
> BackendRoutesHandlersClanAPIResponse api_v1_clans_me_ban_post(request)

Блокировка участника в клане

Блокирует целевого участника в клане с указанием причины (доступно admin и owner)

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_clan_api_response import BackendRoutesHandlersClanAPIResponse
from florenbotsdk.models.backend_routes_handlers_clan_request import BackendRoutesHandlersClanRequest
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
    api_instance = florenbotsdk.ClansApi(api_client)
    request = florenbotsdk.BackendRoutesHandlersClanRequest() # BackendRoutesHandlersClanRequest | Параметры блокировки участника

    try:
        # Блокировка участника в клане
        api_response = api_instance.api_v1_clans_me_ban_post(request)
        print("The response of ClansApi->api_v1_clans_me_ban_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClansApi->api_v1_clans_me_ban_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersClanRequest**](BackendRoutesHandlersClanRequest.md)| Параметры блокировки участника | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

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
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_clans_me_delete**
> BackendRoutesHandlersClanAPIResponse api_v1_clans_me_delete(user_id)

Удаление своего клана

Удаляет клан, если пользователь является его владельцем

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_clan_api_response import BackendRoutesHandlersClanAPIResponse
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
    api_instance = florenbotsdk.ClansApi(api_client)
    user_id = 56 # int | ID пользователя

    try:
        # Удаление своего клана
        api_response = api_instance.api_v1_clans_me_delete(user_id)
        print("The response of ClansApi->api_v1_clans_me_delete:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClansApi->api_v1_clans_me_delete: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **int**| ID пользователя | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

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
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_clans_me_get**
> BackendRoutesHandlersClanAPIResponse api_v1_clans_me_get(user_id)

Текущий клан пользователя

Возвращает информацию о клане, в котором состоит пользователь

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_clan_api_response import BackendRoutesHandlersClanAPIResponse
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
    api_instance = florenbotsdk.ClansApi(api_client)
    user_id = 56 # int | ID пользователя

    try:
        # Текущий клан пользователя
        api_response = api_instance.api_v1_clans_me_get(user_id)
        print("The response of ClansApi->api_v1_clans_me_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClansApi->api_v1_clans_me_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **int**| ID пользователя | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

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

# **api_v1_clans_me_invite_code_delete**
> BackendRoutesHandlersClanAPIResponse api_v1_clans_me_invite_code_delete(user_id, chat_type=chat_type)

Удаление инвайт-кода клана

Удаляет действующий инвайт-код клана (доступно admin и owner)

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_clan_api_response import BackendRoutesHandlersClanAPIResponse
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
    api_instance = florenbotsdk.ClansApi(api_client)
    user_id = 56 # int | ID пользователя
    chat_type = 'chat_type_example' # str | Тип чата (optional)

    try:
        # Удаление инвайт-кода клана
        api_response = api_instance.api_v1_clans_me_invite_code_delete(user_id, chat_type=chat_type)
        print("The response of ClansApi->api_v1_clans_me_invite_code_delete:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClansApi->api_v1_clans_me_invite_code_delete: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **int**| ID пользователя | 
 **chat_type** | **str**| Тип чата | [optional] 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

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
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_clans_me_invite_code_expire_delete**
> BackendRoutesHandlersClanAPIResponse api_v1_clans_me_invite_code_expire_delete(user_id, chat_type=chat_type)

Удаление срока действия инвайт-кода

Удаляет активный таймер истечения инвайт-кода клана из Redis

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_clan_api_response import BackendRoutesHandlersClanAPIResponse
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
    api_instance = florenbotsdk.ClansApi(api_client)
    user_id = 56 # int | ID пользователя
    chat_type = 'chat_type_example' # str | Тип чата (optional)

    try:
        # Удаление срока действия инвайт-кода
        api_response = api_instance.api_v1_clans_me_invite_code_expire_delete(user_id, chat_type=chat_type)
        print("The response of ClansApi->api_v1_clans_me_invite_code_expire_delete:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClansApi->api_v1_clans_me_invite_code_expire_delete: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **int**| ID пользователя | 
 **chat_type** | **str**| Тип чата | [optional] 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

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
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_clans_me_invite_code_expire_post**
> BackendRoutesHandlersClanAPIResponse api_v1_clans_me_invite_code_expire_post(request)

Установка срока действия инвайт-кода

Задаёт время жизни инвайт-кода клана и сохраняет таймер в Redis

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_clan_api_response import BackendRoutesHandlersClanAPIResponse
from florenbotsdk.models.backend_routes_handlers_clan_request import BackendRoutesHandlersClanRequest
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
    api_instance = florenbotsdk.ClansApi(api_client)
    request = florenbotsdk.BackendRoutesHandlersClanRequest() # BackendRoutesHandlersClanRequest | Данные пользователя, тип чата и длительность

    try:
        # Установка срока действия инвайт-кода
        api_response = api_instance.api_v1_clans_me_invite_code_expire_post(request)
        print("The response of ClansApi->api_v1_clans_me_invite_code_expire_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClansApi->api_v1_clans_me_invite_code_expire_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersClanRequest**](BackendRoutesHandlersClanRequest.md)| Данные пользователя, тип чата и длительность | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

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
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_clans_me_invite_code_get**
> BackendRoutesHandlersClanAPIResponse api_v1_clans_me_invite_code_get(user_id)

Получение инвайт-кода клана

Возвращает текущий инвайт-код клана (доступно admin и owner)

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_clan_api_response import BackendRoutesHandlersClanAPIResponse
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
    api_instance = florenbotsdk.ClansApi(api_client)
    user_id = 56 # int | ID пользователя

    try:
        # Получение инвайт-кода клана
        api_response = api_instance.api_v1_clans_me_invite_code_get(user_id)
        print("The response of ClansApi->api_v1_clans_me_invite_code_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClansApi->api_v1_clans_me_invite_code_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **int**| ID пользователя | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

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
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_clans_me_invite_code_post**
> BackendRoutesHandlersClanAPIResponse api_v1_clans_me_invite_code_post(request)

Создание инвайт-кода клана

Генерирует и сохраняет новый инвайт-код для клана (доступно admin и owner)

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_clan_api_response import BackendRoutesHandlersClanAPIResponse
from florenbotsdk.models.backend_routes_handlers_clan_request import BackendRoutesHandlersClanRequest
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
    api_instance = florenbotsdk.ClansApi(api_client)
    request = florenbotsdk.BackendRoutesHandlersClanRequest() # BackendRoutesHandlersClanRequest | Данные пользователя и тип чата

    try:
        # Создание инвайт-кода клана
        api_response = api_instance.api_v1_clans_me_invite_code_post(request)
        print("The response of ClansApi->api_v1_clans_me_invite_code_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClansApi->api_v1_clans_me_invite_code_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersClanRequest**](BackendRoutesHandlersClanRequest.md)| Данные пользователя и тип чата | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_clans_me_invite_code_revoke_post**
> BackendRoutesHandlersClanAPIResponse api_v1_clans_me_invite_code_revoke_post(request)

Перевыпуск инвайт-кода клана

Отзывает текущий инвайт-код и выпускает новый (доступно admin и owner)

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_clan_api_response import BackendRoutesHandlersClanAPIResponse
from florenbotsdk.models.backend_routes_handlers_clan_request import BackendRoutesHandlersClanRequest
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
    api_instance = florenbotsdk.ClansApi(api_client)
    request = florenbotsdk.BackendRoutesHandlersClanRequest() # BackendRoutesHandlersClanRequest | Данные пользователя и тип чата

    try:
        # Перевыпуск инвайт-кода клана
        api_response = api_instance.api_v1_clans_me_invite_code_revoke_post(request)
        print("The response of ClansApi->api_v1_clans_me_invite_code_revoke_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClansApi->api_v1_clans_me_invite_code_revoke_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersClanRequest**](BackendRoutesHandlersClanRequest.md)| Данные пользователя и тип чата | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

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
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_clans_me_kick_post**
> BackendRoutesHandlersClanAPIResponse api_v1_clans_me_kick_post(request)

Исключение участника из клана

Исключает целевого участника из клана по причине (доступно admin и owner)

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_clan_api_response import BackendRoutesHandlersClanAPIResponse
from florenbotsdk.models.backend_routes_handlers_clan_request import BackendRoutesHandlersClanRequest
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
    api_instance = florenbotsdk.ClansApi(api_client)
    request = florenbotsdk.BackendRoutesHandlersClanRequest() # BackendRoutesHandlersClanRequest | Параметры исключения участника

    try:
        # Исключение участника из клана
        api_response = api_instance.api_v1_clans_me_kick_post(request)
        print("The response of ClansApi->api_v1_clans_me_kick_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClansApi->api_v1_clans_me_kick_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersClanRequest**](BackendRoutesHandlersClanRequest.md)| Параметры исключения участника | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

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
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_clans_me_members_get**
> BackendRoutesHandlersClanAPIResponse api_v1_clans_me_members_get(user_id, filter=filter)

Участники клана

Возвращает список участников клана текущего пользователя с фильтрацией active или noactive

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_clan_api_response import BackendRoutesHandlersClanAPIResponse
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
    api_instance = florenbotsdk.ClansApi(api_client)
    user_id = 56 # int | ID пользователя
    filter = 'active' # str | Фильтр участников (active или noactive) (optional) (default to 'active')

    try:
        # Участники клана
        api_response = api_instance.api_v1_clans_me_members_get(user_id, filter=filter)
        print("The response of ClansApi->api_v1_clans_me_members_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClansApi->api_v1_clans_me_members_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **int**| ID пользователя | 
 **filter** | **str**| Фильтр участников (active или noactive) | [optional] [default to &#39;active&#39;]

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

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

# **api_v1_clans_me_role_get**
> BackendRoutesHandlersClanAPIResponse api_v1_clans_me_role_get(user_id)

Роль пользователя в клане

Возвращает текущую роль пользователя в его клане

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_clan_api_response import BackendRoutesHandlersClanAPIResponse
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
    api_instance = florenbotsdk.ClansApi(api_client)
    user_id = 56 # int | ID пользователя

    try:
        # Роль пользователя в клане
        api_response = api_instance.api_v1_clans_me_role_get(user_id)
        print("The response of ClansApi->api_v1_clans_me_role_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClansApi->api_v1_clans_me_role_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **int**| ID пользователя | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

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

# **api_v1_clans_post**
> BackendRoutesHandlersClanAPIResponse api_v1_clans_post(request)

Создание клана

Создаёт новый клан при достаточном балансе пользователя (стоимость 1000)

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_clan_api_response import BackendRoutesHandlersClanAPIResponse
from florenbotsdk.models.backend_routes_handlers_clan_request import BackendRoutesHandlersClanRequest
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
    api_instance = florenbotsdk.ClansApi(api_client)
    request = florenbotsdk.BackendRoutesHandlersClanRequest() # BackendRoutesHandlersClanRequest | Данные для создания клана

    try:
        # Создание клана
        api_response = api_instance.api_v1_clans_post(request)
        print("The response of ClansApi->api_v1_clans_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ClansApi->api_v1_clans_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersClanRequest**](BackendRoutesHandlersClanRequest.md)| Данные для создания клана | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**402** | Payment Required |  -  |
**409** | Conflict |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

