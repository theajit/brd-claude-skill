# Prepend

Description: This operation is used to prepend new values into the array.
Operation Type: array

<aside>
ℹ️

This operation only considers first two variables to return the output.

</aside>

# Validation

There are no validations unique to this operation.

# Allowed Options

# Required Options

# Sample Config

```json
{
    "type": "formulae",
    "operation": "prepend",
    "variables": [
        {
            "type": "attribute",
            "object_type": "response",
            "object_tag": "array_field_tag",
            "object_attribute": "answer"
        },
        {
            "type": "attribute",
            "object_type": "response",
            "object_tag": "text_field_tag",
            "object_attribute": "answer"
        }
    ]
}
```