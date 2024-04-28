Custom Variables allow storing data (as strings, numbers, booleans or JSON arrays/objects) within Firebot to be used in effects.

Optional arguments include a `?` and default to `$null`

`$customVariable[name, propertyPath?, defaultValue?]`
Returns the value of the named custom variable, or `$null` if the variable doesn't exist.
If a property path is provided, data is returned from that position of the path.
`defaultValue` changes the return value when the variable doesn't exist, or has no data at the property path.
When providing a defaultValue with no property path, specify `$null` instead of the property path.

Examples:
- `$customVariable[name]` with value `Firebot` will return `Firebot`
- non-existent variable `$customVariable[test, $null, lorem ipsum]` will return `lorem ipsum`

`$customVariable[name, propertyPath]`
Returns the value at the specified path using dot notation, or `$null` when the variable doesn't exist, or doesn't have data at the specified path.
Example variable data:
```json
{
    "obj": {
        "arr": ["Hello World!", "lorem ipsum"]
    }
}
```
Examples:
- `$customVariable[name, obj.arr.0]` returns `Hello World!`
- `$customVariable[name, obj.arr.2]` returns `$null`
- `$customVariable[name, obj.arr.2, 7]` returns `7`
- `$customVariable[name, obj.invalid]` returns `$null`

References:
- [$null](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Replace-Variables#null)