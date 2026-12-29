# Gopad::AuthApi

All URIs are relative to *https://try.gopad.eu/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**show_auth_config**](AuthApi.md#show_auth_config) | **GET** /auth/config | Fetch how a client signs in at the identity provider |


## show_auth_config

> <AuthConfig> show_auth_config

Fetch how a client signs in at the identity provider

Public. Lists the OpenID Connect issuers a browser can sign in at and the public client id to use with the authorization code flow and PKCE. Gopad itself holds no sessions, the client sends the token it got from the issuer as bearer token.

### Examples

```ruby
require 'time'
require 'gopad'

api_instance = Gopad::AuthApi.new

begin
  # Fetch how a client signs in at the identity provider
  result = api_instance.show_auth_config
  p result
rescue Gopad::ApiError => e
  puts "Error when calling AuthApi->show_auth_config: #{e}"
end
```

#### Using the show_auth_config_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AuthConfig>, Integer, Hash)> show_auth_config_with_http_info

```ruby
begin
  # Fetch how a client signs in at the identity provider
  data, status_code, headers = api_instance.show_auth_config_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AuthConfig>
rescue Gopad::ApiError => e
  puts "Error when calling AuthApi->show_auth_config_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**AuthConfig**](AuthConfig.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

