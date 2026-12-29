# Gopad::DeadLetter

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **sequence** | **Integer** |  |  |
| **queue** | **String** |  |  |
| **error** | **String** |  |  |
| **attempts** | **Integer** |  |  |
| **failed_at** | **Time** |  |  |
| **trace_id** | **String** |  | [optional] |
| **message_id** | **String** |  | [optional] |
| **size** | **Integer** |  |  |

## Example

```ruby
require 'gopad'

instance = Gopad::DeadLetter.new(
  sequence: null,
  queue: null,
  error: null,
  attempts: null,
  failed_at: null,
  trace_id: null,
  message_id: null,
  size: null
)
```

