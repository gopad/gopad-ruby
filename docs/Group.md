# Gopad::Group

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | A ULID | [optional] |
| **slug** | **String** |  | [optional] |
| **name** | **String** |  | [optional] |
| **created_at** | **Time** |  | [optional][readonly] |
| **updated_at** | **Time** |  | [optional][readonly] |

## Example

```ruby
require 'gopad'

instance = Gopad::Group.new(
  id: null,
  slug: null,
  name: null,
  created_at: null,
  updated_at: null
)
```

