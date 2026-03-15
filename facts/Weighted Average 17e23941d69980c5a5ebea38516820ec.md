# Weighted Average

Allowed Options: precision, weights
Required Options: weights
Description: This operation is used to find weighted average of all the given variables.
Operation Type: arithmetic

# Validation

There are no validations unique to this operation.

# Allowed Options

- `precision`
    - int
    - This is used to return output due to `precision` decimal places, if output is a decimal value.
- `weights`
    - list of number
    - This is used to set weights for each values.

# Required Options

- `weights`

# Sample Config

### Sample 1

```json
{
    "type": "formulae",
    "operation": "multiply",
    "options": {
        "precision": 2,
        "weights": [40, 10, 20, 15, 15]
    },
    "variables": [
        {
            "type": "attribute",
            "object_type": "response",
            "object_tag": "number_field_tag",
            "object_attribute": "answer"
        },
        {
            "type": "value",
            "value": 100.347
        },
        {"type": "value", "value":100},
        {"type": "value", "value":50},
        {"type": "value", "value":60},
    ]
}
```

### Sample 2

```json
{
    "type": "formulae",
    "operation": "w_avg",
    "variables": [
        {"type": "value", "value":100},
        {"type": "value", "value":50},
        {"type": "value", "value":60},
    ],
    "options": {
        "weights": [50, 30, 20],
    }
}
/*
In this example, the weighted average is
[(100 * 50) + (50 * 30) + (60 * 20)]/(50 + 30 + 20) = 7700/100 = 77
/*
```