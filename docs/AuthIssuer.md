# Gopad::AuthIssuer

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** |  |  |
| **display** | **String** |  | [optional] |
| **icon** | **String** |  | [optional] |
| **issuer** | **String** |  |  |
| **client_id** | **String** |  |  |
| **scopes** | **Array&lt;String&gt;** |  | [optional] |

## Example

```ruby
require 'gopad'

instance = Gopad::AuthIssuer.new(
  name: null,
  display: null,
  icon: null,
  issuer: null,
  client_id: null,
  scopes: null
)
```

