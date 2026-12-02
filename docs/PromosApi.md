# florenbotsdk.PromosApi

All URIs are relative to *http://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**api_v1_promos_activate_post**](PromosApi.md#api_v1_promos_activate_post) | **POST** /api/v1/promos/activate | Активация промокода
[**api_v1_promos_code_delete**](PromosApi.md#api_v1_promos_code_delete) | **DELETE** /api/v1/promos/{code} | Удаление промокода
[**api_v1_promos_code_expire_delete**](PromosApi.md#api_v1_promos_code_expire_delete) | **DELETE** /api/v1/promos/{code}/expire | Удаление срока действия промокода
[**api_v1_promos_code_expire_post**](PromosApi.md#api_v1_promos_code_expire_post) | **POST** /api/v1/promos/{code}/expire | Установка срока действия промокода
[**api_v1_promos_code_patch**](PromosApi.md#api_v1_promos_code_patch) | **PATCH** /api/v1/promos/{code} | Редактирование промокода
[**api_v1_promos_get**](PromosApi.md#api_v1_promos_get) | **GET** /api/v1/promos | Список промокодов пользователя
[**api_v1_promos_post**](PromosApi.md#api_v1_promos_post) | **POST** /api/v1/promos | Создание промокода
[**api_v1_promos_stats_get**](PromosApi.md#api_v1_promos_stats_get) | **GET** /api/v1/promos/stats | Статистика по промокодам


# **api_v1_promos_activate_post**
> BackendRoutesHandlersPromoAPIResponse api_v1_promos_activate_post(request)

Активация промокода

Активирует промокод для пользователя и начисляет бонус на баланс

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_promo_api_response import BackendRoutesHandlersPromoAPIResponse
from florenbotsdk.models.backend_routes_handlers_promo_request import BackendRoutesHandlersPromoRequest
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
    api_instance = florenbotsdk.PromosApi(api_client)
    request = florenbotsdk.BackendRoutesHandlersPromoRequest() # BackendRoutesHandlersPromoRequest | Данные для активации промокода

    try:
        # Активация промокода
        api_response = api_instance.api_v1_promos_activate_post(request)
        print("The response of PromosApi->api_v1_promos_activate_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PromosApi->api_v1_promos_activate_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersPromoRequest**](BackendRoutesHandlersPromoRequest.md)| Данные для активации промокода | 

### Return type

[**BackendRoutesHandlersPromoAPIResponse**](BackendRoutesHandlersPromoAPIResponse.md)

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

# **api_v1_promos_code_delete**
> BackendRoutesHandlersPromoAPIResponse api_v1_promos_code_delete(code, user_id, chat_id=chat_id)

Удаление промокода

Удаляет промокод по коду (доступно владельцу промокода или создателю чата)

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_promo_api_response import BackendRoutesHandlersPromoAPIResponse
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
    api_instance = florenbotsdk.PromosApi(api_client)
    code = 'code_example' # str | Код промокода
    user_id = 56 # int | ID пользователя
    chat_id = 56 # int | ID чата (optional)

    try:
        # Удаление промокода
        api_response = api_instance.api_v1_promos_code_delete(code, user_id, chat_id=chat_id)
        print("The response of PromosApi->api_v1_promos_code_delete:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PromosApi->api_v1_promos_code_delete: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **code** | **str**| Код промокода | 
 **user_id** | **int**| ID пользователя | 
 **chat_id** | **int**| ID чата | [optional] 

### Return type

[**BackendRoutesHandlersPromoAPIResponse**](BackendRoutesHandlersPromoAPIResponse.md)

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
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_promos_code_expire_delete**
> BackendRoutesHandlersPromoAPIResponse api_v1_promos_code_expire_delete(code, user_id)

Удаление срока действия промокода

Снимает ограничение по времени с промокода и удаляет таймер из Redis

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_promo_api_response import BackendRoutesHandlersPromoAPIResponse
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
    api_instance = florenbotsdk.PromosApi(api_client)
    code = 'code_example' # str | Код промокода
    user_id = 56 # int | ID пользователя

    try:
        # Удаление срока действия промокода
        api_response = api_instance.api_v1_promos_code_expire_delete(code, user_id)
        print("The response of PromosApi->api_v1_promos_code_expire_delete:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PromosApi->api_v1_promos_code_expire_delete: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **code** | **str**| Код промокода | 
 **user_id** | **int**| ID пользователя | 

### Return type

[**BackendRoutesHandlersPromoAPIResponse**](BackendRoutesHandlersPromoAPIResponse.md)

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
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**500** | Internal Server Error |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_promos_code_expire_post**
> BackendRoutesHandlersPromoAPIResponse api_v1_promos_code_expire_post(code, request)

Установка срока действия промокода

Задаёт время истечения промокода и сохраняет таймер в Redis

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_promo_api_response import BackendRoutesHandlersPromoAPIResponse
from florenbotsdk.models.backend_routes_handlers_promo_request import BackendRoutesHandlersPromoRequest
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
    api_instance = florenbotsdk.PromosApi(api_client)
    code = 'code_example' # str | Код промокода
    request = florenbotsdk.BackendRoutesHandlersPromoRequest() # BackendRoutesHandlersPromoRequest | Длительность действия промокода

    try:
        # Установка срока действия промокода
        api_response = api_instance.api_v1_promos_code_expire_post(code, request)
        print("The response of PromosApi->api_v1_promos_code_expire_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PromosApi->api_v1_promos_code_expire_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **code** | **str**| Код промокода | 
 **request** | [**BackendRoutesHandlersPromoRequest**](BackendRoutesHandlersPromoRequest.md)| Длительность действия промокода | 

### Return type

[**BackendRoutesHandlersPromoAPIResponse**](BackendRoutesHandlersPromoAPIResponse.md)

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

# **api_v1_promos_code_patch**
> BackendRoutesHandlersPromoAPIResponse api_v1_promos_code_patch(code, request)

Редактирование промокода

Обновляет параметры промокода его владельцем

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_promo_api_response import BackendRoutesHandlersPromoAPIResponse
from florenbotsdk.models.backend_routes_handlers_promo_request import BackendRoutesHandlersPromoRequest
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
    api_instance = florenbotsdk.PromosApi(api_client)
    code = 'code_example' # str | Код промокода
    request = florenbotsdk.BackendRoutesHandlersPromoRequest() # BackendRoutesHandlersPromoRequest | Новые параметры промокода

    try:
        # Редактирование промокода
        api_response = api_instance.api_v1_promos_code_patch(code, request)
        print("The response of PromosApi->api_v1_promos_code_patch:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PromosApi->api_v1_promos_code_patch: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **code** | **str**| Код промокода | 
 **request** | [**BackendRoutesHandlersPromoRequest**](BackendRoutesHandlersPromoRequest.md)| Новые параметры промокода | 

### Return type

[**BackendRoutesHandlersPromoAPIResponse**](BackendRoutesHandlersPromoAPIResponse.md)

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

# **api_v1_promos_get**
> BackendRoutesHandlersPromoAPIResponse api_v1_promos_get(user_id)

Список промокодов пользователя

Возвращает промокоды, созданные указанным пользователем

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_promo_api_response import BackendRoutesHandlersPromoAPIResponse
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
    api_instance = florenbotsdk.PromosApi(api_client)
    user_id = 56 # int | ID пользователя

    try:
        # Список промокодов пользователя
        api_response = api_instance.api_v1_promos_get(user_id)
        print("The response of PromosApi->api_v1_promos_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PromosApi->api_v1_promos_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **int**| ID пользователя | 

### Return type

[**BackendRoutesHandlersPromoAPIResponse**](BackendRoutesHandlersPromoAPIResponse.md)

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
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_promos_post**
> BackendRoutesHandlersPromoAPIResponse api_v1_promos_post(request)

Создание промокода

Создаёт новый промокод при достаточном балансе пользователя (минимум 2000)

### Example


```python
import florenbotsdk
from florenbotsdk.models.backend_routes_handlers_promo_api_response import BackendRoutesHandlersPromoAPIResponse
from florenbotsdk.models.backend_routes_handlers_promo_request import BackendRoutesHandlersPromoRequest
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
    api_instance = florenbotsdk.PromosApi(api_client)
    request = florenbotsdk.BackendRoutesHandlersPromoRequest() # BackendRoutesHandlersPromoRequest | Данные для создания промокода

    try:
        # Создание промокода
        api_response = api_instance.api_v1_promos_post(request)
        print("The response of PromosApi->api_v1_promos_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PromosApi->api_v1_promos_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersPromoRequest**](BackendRoutesHandlersPromoRequest.md)| Данные для создания промокода | 

### Return type

[**BackendRoutesHandlersPromoAPIResponse**](BackendRoutesHandlersPromoAPIResponse.md)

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

# **api_v1_promos_stats_get**
> ApiV1PromosStatsGet200Response api_v1_promos_stats_get()

Статистика по промокодам

Возвращает статистику активаций и дат создания/обновления промокодов

### Example


```python
import florenbotsdk
from florenbotsdk.models.api_v1_promos_stats_get200_response import ApiV1PromosStatsGet200Response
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
    api_instance = florenbotsdk.PromosApi(api_client)

    try:
        # Статистика по промокодам
        api_response = api_instance.api_v1_promos_stats_get()
        print("The response of PromosApi->api_v1_promos_stats_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PromosApi->api_v1_promos_stats_get: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**ApiV1PromosStatsGet200Response**](ApiV1PromosStatsGet200Response.md)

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

