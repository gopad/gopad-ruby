# Gopad::WorkspaceApi

All URIs are relative to *https://try.gopad.eu/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_workspace**](WorkspaceApi.md#create_workspace) | **POST** /workspaces | Create a new workspace |
| [**create_workspace_document**](WorkspaceApi.md#create_workspace_document) | **POST** /workspaces/{workspace_id}/documents | Create a new document in a workspace |
| [**delete_workspace**](WorkspaceApi.md#delete_workspace) | **DELETE** /workspaces/{workspace_id} | Delete a specific workspace |
| [**delete_workspace_document**](WorkspaceApi.md#delete_workspace_document) | **DELETE** /workspaces/{workspace_id}/documents/{document_id} | Delete a specific document of a workspace |
| [**list_workspace_documents**](WorkspaceApi.md#list_workspace_documents) | **GET** /workspaces/{workspace_id}/documents | Fetch all documents of a workspace |
| [**list_workspaces**](WorkspaceApi.md#list_workspaces) | **GET** /workspaces | Fetch all available workspaces |
| [**show_workspace**](WorkspaceApi.md#show_workspace) | **GET** /workspaces/{workspace_id} | Fetch a specific workspace |
| [**show_workspace_document**](WorkspaceApi.md#show_workspace_document) | **GET** /workspaces/{workspace_id}/documents/{document_id} | Fetch a specific document of a workspace |
| [**update_workspace**](WorkspaceApi.md#update_workspace) | **PUT** /workspaces/{workspace_id} | Update a specific workspace |
| [**update_workspace_document**](WorkspaceApi.md#update_workspace_document) | **PUT** /workspaces/{workspace_id}/documents/{document_id} | Update a specific document of a workspace |


## create_workspace

> <Workspace> create_workspace(create_group_request)

Create a new workspace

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

api_instance = Gopad::WorkspaceApi.new
create_group_request = Gopad::CreateGroupRequest.new # CreateGroupRequest | The workspace data to create

begin
  # Create a new workspace
  result = api_instance.create_workspace(create_group_request)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling WorkspaceApi->create_workspace: #{e}"
end
```

#### Using the create_workspace_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Workspace>, Integer, Hash)> create_workspace_with_http_info(create_group_request)

```ruby
begin
  # Create a new workspace
  data, status_code, headers = api_instance.create_workspace_with_http_info(create_group_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Workspace>
rescue Gopad::ApiError => e
  puts "Error when calling WorkspaceApi->create_workspace_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_group_request** | [**CreateGroupRequest**](CreateGroupRequest.md) | The workspace data to create |  |

### Return type

[**Workspace**](Workspace.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_workspace_document

> <Document> create_workspace_document(workspace_id, create_workspace_document_request)

Create a new document in a workspace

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

api_instance = Gopad::WorkspaceApi.new
workspace_id = '"workspace-1"' # String | A workspace identifier or slug
create_workspace_document_request = Gopad::CreateWorkspaceDocumentRequest.new # CreateWorkspaceDocumentRequest | The document data to create

begin
  # Create a new document in a workspace
  result = api_instance.create_workspace_document(workspace_id, create_workspace_document_request)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling WorkspaceApi->create_workspace_document: #{e}"
end
```

#### Using the create_workspace_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Document>, Integer, Hash)> create_workspace_document_with_http_info(workspace_id, create_workspace_document_request)

```ruby
begin
  # Create a new document in a workspace
  data, status_code, headers = api_instance.create_workspace_document_with_http_info(workspace_id, create_workspace_document_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Document>
rescue Gopad::ApiError => e
  puts "Error when calling WorkspaceApi->create_workspace_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **workspace_id** | **String** | A workspace identifier or slug |  |
| **create_workspace_document_request** | [**CreateWorkspaceDocumentRequest**](CreateWorkspaceDocumentRequest.md) | The document data to create |  |

### Return type

[**Document**](Document.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_workspace

> <Notification> delete_workspace(workspace_id)

Delete a specific workspace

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

api_instance = Gopad::WorkspaceApi.new
workspace_id = '"workspace-1"' # String | A workspace identifier or slug

begin
  # Delete a specific workspace
  result = api_instance.delete_workspace(workspace_id)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling WorkspaceApi->delete_workspace: #{e}"
end
```

#### Using the delete_workspace_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Notification>, Integer, Hash)> delete_workspace_with_http_info(workspace_id)

```ruby
begin
  # Delete a specific workspace
  data, status_code, headers = api_instance.delete_workspace_with_http_info(workspace_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Notification>
rescue Gopad::ApiError => e
  puts "Error when calling WorkspaceApi->delete_workspace_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **workspace_id** | **String** | A workspace identifier or slug |  |

### Return type

[**Notification**](Notification.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_workspace_document

> <Notification> delete_workspace_document(workspace_id, document_id)

Delete a specific document of a workspace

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

api_instance = Gopad::WorkspaceApi.new
workspace_id = '"workspace-1"' # String | A workspace identifier or slug
document_id = '"document-1"' # String | A document identifier or slug

begin
  # Delete a specific document of a workspace
  result = api_instance.delete_workspace_document(workspace_id, document_id)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling WorkspaceApi->delete_workspace_document: #{e}"
end
```

#### Using the delete_workspace_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Notification>, Integer, Hash)> delete_workspace_document_with_http_info(workspace_id, document_id)

```ruby
begin
  # Delete a specific document of a workspace
  data, status_code, headers = api_instance.delete_workspace_document_with_http_info(workspace_id, document_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Notification>
rescue Gopad::ApiError => e
  puts "Error when calling WorkspaceApi->delete_workspace_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **workspace_id** | **String** | A workspace identifier or slug |  |
| **document_id** | **String** | A document identifier or slug |  |

### Return type

[**Notification**](Notification.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_workspace_documents

> <ListWorkspaceDocuments200Response> list_workspace_documents(workspace_id, opts)

Fetch all documents of a workspace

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

api_instance = Gopad::WorkspaceApi.new
workspace_id = '"workspace-1"' # String | A workspace identifier or slug
opts = {
  search: 'search_example', # String | Search query
  sort: 'sort_example', # String | Sorting column
  order: 'asc', # String | Sorting order
  limit: 100, # Integer | Paging limit
  offset: 0 # Integer | Paging offset
}

begin
  # Fetch all documents of a workspace
  result = api_instance.list_workspace_documents(workspace_id, opts)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling WorkspaceApi->list_workspace_documents: #{e}"
end
```

#### Using the list_workspace_documents_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListWorkspaceDocuments200Response>, Integer, Hash)> list_workspace_documents_with_http_info(workspace_id, opts)

```ruby
begin
  # Fetch all documents of a workspace
  data, status_code, headers = api_instance.list_workspace_documents_with_http_info(workspace_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListWorkspaceDocuments200Response>
rescue Gopad::ApiError => e
  puts "Error when calling WorkspaceApi->list_workspace_documents_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **workspace_id** | **String** | A workspace identifier or slug |  |
| **search** | **String** | Search query | [optional] |
| **sort** | **String** | Sorting column | [optional] |
| **order** | **String** | Sorting order | [optional][default to &#39;asc&#39;] |
| **limit** | **Integer** | Paging limit | [optional][default to 100] |
| **offset** | **Integer** | Paging offset | [optional][default to 0] |

### Return type

[**ListWorkspaceDocuments200Response**](ListWorkspaceDocuments200Response.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_workspaces

> <ListWorkspaces200Response> list_workspaces(opts)

Fetch all available workspaces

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

api_instance = Gopad::WorkspaceApi.new
opts = {
  search: 'search_example', # String | Search query
  sort: 'sort_example', # String | Sorting column
  order: 'asc', # String | Sorting order
  limit: 100, # Integer | Paging limit
  offset: 0 # Integer | Paging offset
}

begin
  # Fetch all available workspaces
  result = api_instance.list_workspaces(opts)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling WorkspaceApi->list_workspaces: #{e}"
end
```

#### Using the list_workspaces_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListWorkspaces200Response>, Integer, Hash)> list_workspaces_with_http_info(opts)

```ruby
begin
  # Fetch all available workspaces
  data, status_code, headers = api_instance.list_workspaces_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListWorkspaces200Response>
rescue Gopad::ApiError => e
  puts "Error when calling WorkspaceApi->list_workspaces_with_http_info: #{e}"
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

[**ListWorkspaces200Response**](ListWorkspaces200Response.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## show_workspace

> <Workspace> show_workspace(workspace_id)

Fetch a specific workspace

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

api_instance = Gopad::WorkspaceApi.new
workspace_id = '"workspace-1"' # String | A workspace identifier or slug

begin
  # Fetch a specific workspace
  result = api_instance.show_workspace(workspace_id)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling WorkspaceApi->show_workspace: #{e}"
end
```

#### Using the show_workspace_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Workspace>, Integer, Hash)> show_workspace_with_http_info(workspace_id)

```ruby
begin
  # Fetch a specific workspace
  data, status_code, headers = api_instance.show_workspace_with_http_info(workspace_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Workspace>
rescue Gopad::ApiError => e
  puts "Error when calling WorkspaceApi->show_workspace_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **workspace_id** | **String** | A workspace identifier or slug |  |

### Return type

[**Workspace**](Workspace.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## show_workspace_document

> <Document> show_workspace_document(workspace_id, document_id)

Fetch a specific document of a workspace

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

api_instance = Gopad::WorkspaceApi.new
workspace_id = '"workspace-1"' # String | A workspace identifier or slug
document_id = '"document-1"' # String | A document identifier or slug

begin
  # Fetch a specific document of a workspace
  result = api_instance.show_workspace_document(workspace_id, document_id)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling WorkspaceApi->show_workspace_document: #{e}"
end
```

#### Using the show_workspace_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Document>, Integer, Hash)> show_workspace_document_with_http_info(workspace_id, document_id)

```ruby
begin
  # Fetch a specific document of a workspace
  data, status_code, headers = api_instance.show_workspace_document_with_http_info(workspace_id, document_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Document>
rescue Gopad::ApiError => e
  puts "Error when calling WorkspaceApi->show_workspace_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **workspace_id** | **String** | A workspace identifier or slug |  |
| **document_id** | **String** | A document identifier or slug |  |

### Return type

[**Document**](Document.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_workspace

> <Workspace> update_workspace(workspace_id, create_group_request)

Update a specific workspace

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

api_instance = Gopad::WorkspaceApi.new
workspace_id = '"workspace-1"' # String | A workspace identifier or slug
create_group_request = Gopad::CreateGroupRequest.new # CreateGroupRequest | The workspace data to update

begin
  # Update a specific workspace
  result = api_instance.update_workspace(workspace_id, create_group_request)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling WorkspaceApi->update_workspace: #{e}"
end
```

#### Using the update_workspace_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Workspace>, Integer, Hash)> update_workspace_with_http_info(workspace_id, create_group_request)

```ruby
begin
  # Update a specific workspace
  data, status_code, headers = api_instance.update_workspace_with_http_info(workspace_id, create_group_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Workspace>
rescue Gopad::ApiError => e
  puts "Error when calling WorkspaceApi->update_workspace_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **workspace_id** | **String** | A workspace identifier or slug |  |
| **create_group_request** | [**CreateGroupRequest**](CreateGroupRequest.md) | The workspace data to update |  |

### Return type

[**Workspace**](Workspace.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_workspace_document

> <Document> update_workspace_document(workspace_id, document_id, create_workspace_document_request)

Update a specific document of a workspace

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

api_instance = Gopad::WorkspaceApi.new
workspace_id = '"workspace-1"' # String | A workspace identifier or slug
document_id = '"document-1"' # String | A document identifier or slug
create_workspace_document_request = Gopad::CreateWorkspaceDocumentRequest.new # CreateWorkspaceDocumentRequest | The document data to update

begin
  # Update a specific document of a workspace
  result = api_instance.update_workspace_document(workspace_id, document_id, create_workspace_document_request)
  p result
rescue Gopad::ApiError => e
  puts "Error when calling WorkspaceApi->update_workspace_document: #{e}"
end
```

#### Using the update_workspace_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Document>, Integer, Hash)> update_workspace_document_with_http_info(workspace_id, document_id, create_workspace_document_request)

```ruby
begin
  # Update a specific document of a workspace
  data, status_code, headers = api_instance.update_workspace_document_with_http_info(workspace_id, document_id, create_workspace_document_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Document>
rescue Gopad::ApiError => e
  puts "Error when calling WorkspaceApi->update_workspace_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **workspace_id** | **String** | A workspace identifier or slug |  |
| **document_id** | **String** | A document identifier or slug |  |
| **create_workspace_document_request** | [**CreateWorkspaceDocumentRequest**](CreateWorkspaceDocumentRequest.md) | The document data to update |  |

### Return type

[**Document**](Document.md)

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

