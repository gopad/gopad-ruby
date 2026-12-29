# Gopad::Document

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | A ULID | [optional] |
| **workspace_id** | **String** | A ULID | [optional] |
| **slug** | **String** |  | [optional] |
| **title** | **String** |  | [optional] |
| **content** | **String** |  | [optional] |
| **created_at** | **Time** |  | [optional][readonly] |
| **updated_at** | **Time** |  | [optional][readonly] |

## Example

```ruby
require 'gopad'

instance = Gopad::Document.new(
  id: null,
  workspace_id: null,
  slug: null,
  title: null,
  content: null,
  created_at: null,
  updated_at: null
)
```

