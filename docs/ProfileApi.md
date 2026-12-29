# Gopad::ProfileApi

All URIs are relative to *https://try.gopad.eu/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_profile_token**](ProfileApi.md#create_profile_token) | **POST** /profile/tokens | Create an access token for the current user |
| [**delete_profile_token**](ProfileApi.md#delete_profile_token) | **DELETE** /profile/tokens/{token_id} | Revoke an access token of the current user |
| [**list_profile_tokens**](ProfileApi.md#list_profile_tokens) | **GET** /profile/tokens | Fetch the access tokens of the current user |
| [**show_profile**](ProfileApi.md#show_profile) | **GET** /profile/self | Fetch profile details of the personal account |
| [**update_profile**](ProfileApi.md#update_profile) | **PUT** /profile/self | Update your own profile information |


## create_profile_token

> <AccessTokenCreated> create_profile_token(create_profile_token_request)

Create an access token for the current user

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

api_instance = Gopad::ProfileApi.new
create_profile_token_request = Gopad::CreateProfileTokenRequest.new({name: 'name_example'}) # CreateProfileTokenRequest | The access token to create

begin
  # Create an access token for the current user
  result = api_instance.create_profile_token(create_profile_token_request)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling ProfileApi->create_profile_token: #{e}"
end
```

#### Using the create_profile_token_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AccessTokenCreated>, Integer, Hash)> create_profile_token_with_http_info(create_profile_token_request)

```ruby
begin
  # Create an access token for the current user
  data, status_code, headers = api_instance.create_profile_token_with_http_info(create_profile_token_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AccessTokenCreated>
rescue Gopad::ApiError => e
  puts "Error when calling ProfileApi->create_profile_token_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_profile_token_request** | [**CreateProfileTokenRequest**](CreateProfileTokenRequest.md) | The access token to create |  |

### Return type

[**AccessTokenCreated**](AccessTokenCreated.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_profile_token

> <Notification> delete_profile_token(token_id)

Revoke an access token of the current user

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

api_instance = Gopad::ProfileApi.new
token_id = '"01JABCDEF"' # String | An access token identifier

begin
  # Revoke an access token of the current user
  result = api_instance.delete_profile_token(token_id)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling ProfileApi->delete_profile_token: #{e}"
end
```

#### Using the delete_profile_token_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Notification>, Integer, Hash)> delete_profile_token_with_http_info(token_id)

```ruby
begin
  # Revoke an access token of the current user
  data, status_code, headers = api_instance.delete_profile_token_with_http_info(token_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Notification>
rescue Gopad::ApiError => e
  puts "Error when calling ProfileApi->delete_profile_token_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **token_id** | **String** | An access token identifier |  |

### Return type

[**Notification**](Notification.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_profile_tokens

> <ListProfileTokens200Response> list_profile_tokens

Fetch the access tokens of the current user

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

api_instance = Gopad::ProfileApi.new

begin
  # Fetch the access tokens of the current user
  result = api_instance.list_profile_tokens
  p result
rescue Gopad::ApiError => e
  puts "Error when calling ProfileApi->list_profile_tokens: #{e}"
end
```

#### Using the list_profile_tokens_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListProfileTokens200Response>, Integer, Hash)> list_profile_tokens_with_http_info

```ruby
begin
  # Fetch the access tokens of the current user
  data, status_code, headers = api_instance.list_profile_tokens_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListProfileTokens200Response>
rescue Gopad::ApiError => e
  puts "Error when calling ProfileApi->list_profile_tokens_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**ListProfileTokens200Response**](ListProfileTokens200Response.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## show_profile

> <Profile> show_profile

Fetch profile details of the personal account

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

api_instance = Gopad::ProfileApi.new

begin
  # Fetch profile details of the personal account
  result = api_instance.show_profile
  p result
rescue Gopad::ApiError => e
  puts "Error when calling ProfileApi->show_profile: #{e}"
end
```

#### Using the show_profile_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Profile>, Integer, Hash)> show_profile_with_http_info

```ruby
begin
  # Fetch profile details of the personal account
  data, status_code, headers = api_instance.show_profile_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Profile>
rescue Gopad::ApiError => e
  puts "Error when calling ProfileApi->show_profile_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**Profile**](Profile.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_profile

> <Profile> update_profile(update_profile_request)

Update your own profile information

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

api_instance = Gopad::ProfileApi.new
update_profile_request = Gopad::UpdateProfileRequest.new # UpdateProfileRequest | The profile data to update

begin
  # Update your own profile information
  result = api_instance.update_profile(update_profile_request)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling ProfileApi->update_profile: #{e}"
end
```

#### Using the update_profile_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Profile>, Integer, Hash)> update_profile_with_http_info(update_profile_request)

```ruby
begin
  # Update your own profile information
  data, status_code, headers = api_instance.update_profile_with_http_info(update_profile_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Profile>
rescue Gopad::ApiError => e
  puts "Error when calling ProfileApi->update_profile_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **update_profile_request** | [**UpdateProfileRequest**](UpdateProfileRequest.md) | The profile data to update |  |

### Return type

[**Profile**](Profile.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

