# Gopad::AdminApi

All URIs are relative to *https://try.gopad.eu/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**discard_dead_letter**](AdminApi.md#discard_dead_letter) | **DELETE** /admin/dead-letters/{sequence} | Discard a dead letter for good |
| [**list_dead_letters**](AdminApi.md#list_dead_letters) | **GET** /admin/dead-letters | Fetch all dead letters of the job queue |
| [**retry_dead_letter**](AdminApi.md#retry_dead_letter) | **POST** /admin/dead-letters/{sequence}/retry | Put a dead letter back on its queue as a new job |


## discard_dead_letter

> <Notification> discard_dead_letter(sequence)

Discard a dead letter for good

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

api_instance = Gopad::AdminApi.new
sequence = 1 # Integer | The sequence of a dead letter

begin
  # Discard a dead letter for good
  result = api_instance.discard_dead_letter(sequence)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling AdminApi->discard_dead_letter: #{e}"
end
```

#### Using the discard_dead_letter_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Notification>, Integer, Hash)> discard_dead_letter_with_http_info(sequence)

```ruby
begin
  # Discard a dead letter for good
  data, status_code, headers = api_instance.discard_dead_letter_with_http_info(sequence)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Notification>
rescue Gopad::ApiError => e
  puts "Error when calling AdminApi->discard_dead_letter_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **sequence** | **Integer** | The sequence of a dead letter |  |

### Return type

[**Notification**](Notification.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_dead_letters

> <ListDeadLetters200Response> list_dead_letters(opts)

Fetch all dead letters of the job queue

Without a sort or with the sort failed_at the queue is read in the order the jobs failed, oldest first or newest first by order, and a page reads no more than the entries it skips and returns. Any other sort (queue, attempts) loads at most the first 5000 entries of the queue into memory, sorts them and pages them, the total is then the number of entries loaded.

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

api_instance = Gopad::AdminApi.new
opts = {
  sort: 'sort_example', # String | Sorting column
  order: 'asc', # String | Sorting order
  limit: 100, # Integer | Paging limit
  offset: 0 # Integer | Paging offset
}

begin
  # Fetch all dead letters of the job queue
  result = api_instance.list_dead_letters(opts)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling AdminApi->list_dead_letters: #{e}"
end
```

#### Using the list_dead_letters_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListDeadLetters200Response>, Integer, Hash)> list_dead_letters_with_http_info(opts)

```ruby
begin
  # Fetch all dead letters of the job queue
  data, status_code, headers = api_instance.list_dead_letters_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListDeadLetters200Response>
rescue Gopad::ApiError => e
  puts "Error when calling AdminApi->list_dead_letters_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **sort** | **String** | Sorting column | [optional] |
| **order** | **String** | Sorting order | [optional][default to &#39;asc&#39;] |
| **limit** | **Integer** | Paging limit | [optional][default to 100] |
| **offset** | **Integer** | Paging offset | [optional][default to 0] |

### Return type

[**ListDeadLetters200Response**](ListDeadLetters200Response.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## retry_dead_letter

> <Notification> retry_dead_letter(sequence)

Put a dead letter back on its queue as a new job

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

api_instance = Gopad::AdminApi.new
sequence = 1 # Integer | The sequence of a dead letter

begin
  # Put a dead letter back on its queue as a new job
  result = api_instance.retry_dead_letter(sequence)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling AdminApi->retry_dead_letter: #{e}"
end
```

#### Using the retry_dead_letter_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Notification>, Integer, Hash)> retry_dead_letter_with_http_info(sequence)

```ruby
begin
  # Put a dead letter back on its queue as a new job
  data, status_code, headers = api_instance.retry_dead_letter_with_http_info(sequence)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Notification>
rescue Gopad::ApiError => e
  puts "Error when calling AdminApi->retry_dead_letter_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **sequence** | **Integer** | The sequence of a dead letter |  |

### Return type

[**Notification**](Notification.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

