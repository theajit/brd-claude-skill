# Formulae

Description: This is used to perform complex operations (for instance sum) on workflow state information.
Shorthand Support: No
Type: formulae

# Syntax

This has following attributes:

- `type`
    - This is required.
    - Value for this is `formulae` always
- `operation`
    - This is required.
    - Valid values are:
        - `sum`
            - Takes list of values and calculates sum of values
        - `multiply`
            - Takes list of values, and returns product of values
        
        - `divide`
            - Takes list of values, and returns division result of values
        - `min`
            - Takes list of values, and returns minimum value
        - `max`
            - Takes list of values, and returns maximum value
        - `difference`
            - Takes list of values, and return final difference of values
        - `avg`
            - Takes list of values, and returns average/mean of values
        - `w_avg`
            - Takes list of values along with their weights, and returns weighted average of values
        - `concat`
            - 
        
        - `len`
        - `substr`
        - `replace`
        - `split`
        - `uppercase`
        - `count`
        - `append`
        - `prepend`
        - `coalesce`
- `variables`
    - This is required
    - This is list of facts. Size of list depends upon the operation defined.
    - For `now` operation, it can be empty list. For all others it must be non-empty
- `options`
    - This is optional
    - It is a key-value pair.
    - This is dependent on operation defined.

### Sample Structure

```json
{
    "type": "fact",
    "operation": "<operation name>",
    "variables": [  // list of facts
        <fact_1>,
        <fact_2>
    ],
    "options": {
        "<option_1>": <value>,
        "<option_2>": <value>,
    }
}
```

# Validations

# **Supported Operations**

[Operations](Operations%2017e23941d69980f09fa7eb4eb130500c.csv)

# Examples

## Weighted average

- Sample
    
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
    

## Coalesce

- Sample
    
    ```json
    {
        "type": "formulae",
        "operation": "coalesce",
        "options": {
             "default_value": ""
         },
        "variables": [
             {"type": "attribute", "object_type": "response", "object_tag": "field_1_tag", "object_attribute": "answer"},
             {"type": "attribute", "object_type": "response", "object_tag": "field_2_tag", "object_attribute": "answer"},
             {"type": "attribute", "object_type": "response", "object_tag": "field_3_tag", "object_attribute": "answer"},
        ]
    }
    ```