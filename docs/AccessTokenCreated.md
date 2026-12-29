# Gopad::AccessTokenCreated

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | A ULID |  |
| **name** | **String** |  |  |
| **prefix** | **String** |  |  |
| **scope** | **String** |  |  |
| **expires_at** | **Time** |  | [optional] |
| **last_used_at** | **Time** |  | [optional] |
| **created_at** | **Time** |  |  |
| **token** | **String** |  |  |

## Example

```ruby
require 'gopad'

instance = Gopad::AccessTokenCreated.new(
  id: null,
  name: null,
  prefix: null,
  scope: null,
  expires_at: null,
  last_used_at: null,
  created_at: null,
  token: null
)
```

