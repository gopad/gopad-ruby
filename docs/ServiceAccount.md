# Gopad::ServiceAccount

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | A ULID |  |
| **username** | **String** |  |  |
| **fullname** | **String** |  | [optional] |
| **active** | **Boolean** |  |  |
| **created_at** | **Time** |  | [optional] |
| **updated_at** | **Time** |  | [optional] |

## Example

```ruby
require 'gopad'

instance = Gopad::ServiceAccount.new(
  id: null,
  username: null,
  fullname: null,
  active: null,
  created_at: null,
  updated_at: null
)
```

