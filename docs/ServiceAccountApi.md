# Gopad::ServiceAccountApi

All URIs are relative to *https://try.gopad.eu/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_service_account**](ServiceAccountApi.md#create_service_account) | **POST** /service-accounts | Create a service account |
| [**create_service_account_token**](ServiceAccountApi.md#create_service_account_token) | **POST** /service-accounts/{service_account_id}/tokens | Create an access token for a service account |
| [**delete_service_account**](ServiceAccountApi.md#delete_service_account) | **DELETE** /service-accounts/{service_account_id} | Delete a service account and its tokens |
| [**delete_service_account_token**](ServiceAccountApi.md#delete_service_account_token) | **DELETE** /service-accounts/{service_account_id}/tokens/{token_id} | Revoke an access token of a service account |
| [**list_service_account_tokens**](ServiceAccountApi.md#list_service_account_tokens) | **GET** /service-accounts/{service_account_id}/tokens | Fetch the access tokens of a service account |
| [**list_service_accounts**](ServiceAccountApi.md#list_service_accounts) | **GET** /service-accounts | Fetch all service accounts |
| [**update_service_account**](ServiceAccountApi.md#update_service_account) | **PUT** /service-accounts/{service_account_id} | Update a service account |


## create_service_account

> <ServiceAccount> create_service_account(create_service_account_request)

Create a service account

### Examples

```ruby
require 'time'
require 'gopad'
# setup authorization
Gopad.configure do |config|
  # Configure API key authorization: Header
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'

  # Configure Bearer authorization: Bearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Gopad::ServiceAccountApi.new
create_service_account_request = Gopad::CreateServiceAccountRequest.new({username: 'username_example'}) # CreateServiceAccountRequest | The service account to create

begin
  # Create a service account
  result = api_instance.create_service_account(create_service_account_request)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling ServiceAccountApi->create_service_account: #{e}"
end
```

#### Using the create_service_account_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ServiceAccount>, Integer, Hash)> create_service_account_with_http_info(create_service_account_request)

```ruby
begin
  # Create a service account
  data, status_code, headers = api_instance.create_service_account_with_http_info(create_service_account_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ServiceAccount>
rescue Gopad::ApiError => e
  puts "Error when calling ServiceAccountApi->create_service_account_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_service_account_request** | [**CreateServiceAccountRequest**](CreateServiceAccountRequest.md) | The service account to create |  |

### Return type

[**ServiceAccount**](ServiceAccount.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_service_account_token

> <AccessTokenCreated> create_service_account_token(service_account_id, create_profile_token_request)

Create an access token for a service account

### Examples

```ruby
require 'time'
require 'gopad'
# setup authorization
Gopad.configure do |config|
  # Configure API key authorization: Header
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'

  # Configure Bearer authorization: Bearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Gopad::ServiceAccountApi.new
service_account_id = '"deploy-bot"' # String | A service account identifier or username
create_profile_token_request = Gopad::CreateProfileTokenRequest.new({name: 'name_example'}) # CreateProfileTokenRequest | The access token to create

begin
  # Create an access token for a service account
  result = api_instance.create_service_account_token(service_account_id, create_profile_token_request)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling ServiceAccountApi->create_service_account_token: #{e}"
end
```

#### Using the create_service_account_token_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AccessTokenCreated>, Integer, Hash)> create_service_account_token_with_http_info(service_account_id, create_profile_token_request)

```ruby
begin
  # Create an access token for a service account
  data, status_code, headers = api_instance.create_service_account_token_with_http_info(service_account_id, create_profile_token_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AccessTokenCreated>
rescue Gopad::ApiError => e
  puts "Error when calling ServiceAccountApi->create_service_account_token_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **service_account_id** | **String** | A service account identifier or username |  |
| **create_profile_token_request** | [**CreateProfileTokenRequest**](CreateProfileTokenRequest.md) | The access token to create |  |

### Return type

[**AccessTokenCreated**](AccessTokenCreated.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_service_account

> <Notification> delete_service_account(service_account_id)

Delete a service account and its tokens

### Examples

```ruby
require 'time'
require 'gopad'
# setup authorization
Gopad.configure do |config|
  # Configure API key authorization: Header
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'

  # Configure Bearer authorization: Bearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Gopad::ServiceAccountApi.new
service_account_id = '"deploy-bot"' # String | A service account identifier or username

begin
  # Delete a service account and its tokens
  result = api_instance.delete_service_account(service_account_id)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling ServiceAccountApi->delete_service_account: #{e}"
end
```

#### Using the delete_service_account_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Notification>, Integer, Hash)> delete_service_account_with_http_info(service_account_id)

```ruby
begin
  # Delete a service account and its tokens
  data, status_code, headers = api_instance.delete_service_account_with_http_info(service_account_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Notification>
rescue Gopad::ApiError => e
  puts "Error when calling ServiceAccountApi->delete_service_account_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **service_account_id** | **String** | A service account identifier or username |  |

### Return type

[**Notification**](Notification.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_service_account_token

> <Notification> delete_service_account_token(service_account_id, token_id)

Revoke an access token of a service account

### Examples

```ruby
require 'time'
require 'gopad'
# setup authorization
Gopad.configure do |config|
  # Configure API key authorization: Header
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'

  # Configure Bearer authorization: Bearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Gopad::ServiceAccountApi.new
service_account_id = '"deploy-bot"' # String | A service account identifier or username
token_id = '"01JABCDEF"' # String | An access token identifier

begin
  # Revoke an access token of a service account
  result = api_instance.delete_service_account_token(service_account_id, token_id)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling ServiceAccountApi->delete_service_account_token: #{e}"
end
```

#### Using the delete_service_account_token_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Notification>, Integer, Hash)> delete_service_account_token_with_http_info(service_account_id, token_id)

```ruby
begin
  # Revoke an access token of a service account
  data, status_code, headers = api_instance.delete_service_account_token_with_http_info(service_account_id, token_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Notification>
rescue Gopad::ApiError => e
  puts "Error when calling ServiceAccountApi->delete_service_account_token_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **service_account_id** | **String** | A service account identifier or username |  |
| **token_id** | **String** | An access token identifier |  |

### Return type

[**Notification**](Notification.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_service_account_tokens

> <ListProfileTokens200Response> list_service_account_tokens(service_account_id)

Fetch the access tokens of a service account

### Examples

```ruby
require 'time'
require 'gopad'
# setup authorization
Gopad.configure do |config|
  # Configure API key authorization: Header
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'

  # Configure Bearer authorization: Bearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Gopad::ServiceAccountApi.new
service_account_id = '"deploy-bot"' # String | A service account identifier or username

begin
  # Fetch the access tokens of a service account
  result = api_instance.list_service_account_tokens(service_account_id)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling ServiceAccountApi->list_service_account_tokens: #{e}"
end
```

#### Using the list_service_account_tokens_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListProfileTokens200Response>, Integer, Hash)> list_service_account_tokens_with_http_info(service_account_id)

```ruby
begin
  # Fetch the access tokens of a service account
  data, status_code, headers = api_instance.list_service_account_tokens_with_http_info(service_account_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListProfileTokens200Response>
rescue Gopad::ApiError => e
  puts "Error when calling ServiceAccountApi->list_service_account_tokens_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **service_account_id** | **String** | A service account identifier or username |  |

### Return type

[**ListProfileTokens200Response**](ListProfileTokens200Response.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_service_accounts

> <ListServiceAccounts200Response> list_service_accounts(opts)

Fetch all service accounts

### Examples

```ruby
require 'time'
require 'gopad'
# setup authorization
Gopad.configure do |config|
  # Configure API key authorization: Header
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'

  # Configure Bearer authorization: Bearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Gopad::ServiceAccountApi.new
opts = {
  search: 'search_example', # String | Search query
  sort: 'sort_example', # String | Sorting column
  order: 'asc', # String | Sorting order
  limit: 100, # Integer | Paging limit
  offset: 0 # Integer | Paging offset
}

begin
  # Fetch all service accounts
  result = api_instance.list_service_accounts(opts)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling ServiceAccountApi->list_service_accounts: #{e}"
end
```

#### Using the list_service_accounts_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListServiceAccounts200Response>, Integer, Hash)> list_service_accounts_with_http_info(opts)

```ruby
begin
  # Fetch all service accounts
  data, status_code, headers = api_instance.list_service_accounts_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListServiceAccounts200Response>
rescue Gopad::ApiError => e
  puts "Error when calling ServiceAccountApi->list_service_accounts_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **search** | **String** | Search query | [optional] |
| **sort** | **String** | Sorting column | [optional] |
| **order** | **String** | Sorting order | [optional][default to &#39;asc&#39;] |
| **limit** | **Integer** | Paging limit | [optional][default to 100] |
| **offset** | **Integer** | Paging offset | [optional][default to 0] |

### Return type

[**ListServiceAccounts200Response**](ListServiceAccounts200Response.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_service_account

> <ServiceAccount> update_service_account(service_account_id, update_service_account_request)

Update a service account

### Examples

```ruby
require 'time'
require 'gopad'
# setup authorization
Gopad.configure do |config|
  # Configure API key authorization: Header
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'

  # Configure Bearer authorization: Bearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Gopad::ServiceAccountApi.new
service_account_id = '"deploy-bot"' # String | A service account identifier or username
update_service_account_request = Gopad::UpdateServiceAccountRequest.new # UpdateServiceAccountRequest | The service account to update

begin
  # Update a service account
  result = api_instance.update_service_account(service_account_id, update_service_account_request)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling ServiceAccountApi->update_service_account: #{e}"
end
```

#### Using the update_service_account_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ServiceAccount>, Integer, Hash)> update_service_account_with_http_info(service_account_id, update_service_account_request)

```ruby
begin
  # Update a service account
  data, status_code, headers = api_instance.update_service_account_with_http_info(service_account_id, update_service_account_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ServiceAccount>
rescue Gopad::ApiError => e
  puts "Error when calling ServiceAccountApi->update_service_account_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **service_account_id** | **String** | A service account identifier or username |  |
| **update_service_account_request** | [**UpdateServiceAccountRequest**](UpdateServiceAccountRequest.md) | The service account to update |  |

### Return type

[**ServiceAccount**](ServiceAccount.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

