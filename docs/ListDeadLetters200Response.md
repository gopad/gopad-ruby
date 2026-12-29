# Gopad::ListDeadLetters200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **total** | **Integer** |  |  |
| **limit** | **Integer** |  |  |
| **offset** | **Integer** |  |  |
| **dead_letters** | [**Array&lt;DeadLetter&gt;**](DeadLetter.md) |  |  |

## Example

```ruby
require 'gopad'

instance = Gopad::ListDeadLetters200Response.new(
  total: null,
  limit: null,
  offset: null,
  dead_letters: null
)
```

