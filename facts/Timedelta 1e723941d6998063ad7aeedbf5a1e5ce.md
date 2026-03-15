# Timedelta

Allowed Options: subtract, units
Required Options: units
Description: This formula can be used to add or subtract a time delta to a timestamp
Operation Type: date

# Description

This formula can be used to add or subtract 

# Validation

- `units` option can have the following keys:
    - minutes
    - hours
    - days
    - Any key apart from these will cause a validation error
    - The values against these keys must be integers
- `subtract` option is optional and is `false` by default.
    - It must be a boolean
- This operation only picks first variable from variables list. If multiple variables are provided, then everything after first variable config is skipped.
    - Validation for this will be added later on.

# Sample Config

- Add timedelta to a given hardcoded timestring
    
    ```json
    {
        "type": "formulae",
        "operation": "timedelta",
        "variables": [
            {
                "type": "formulae",
                "operation": "to_datetime",
                "variables": [{"type": "value", "value": "2023-01-02 05:00:00"}],
                "options": {"from_format": "%Y-%m-%d %H:%M:%S"},
            }
        ],
        "options": {"units": {"days": 1, "hours": 2, "minutes": 30}, "subtract": false},
    }
    ```
    
- Add timedelta to current timestamp
    
    ```json
    {
        "type": "formulae",
        "operation": "timedelta",
        "variables": [
            {
                "type": "formulae",
                "operation": "now",
                "variables": []
            }
        ],
        "options": {"units": {"days": 1, "hours": 2, "minutes": 30}, "subtract": false},
    }
    ```
    
- Add time delta to a step’s completed_at timestamp
    
    ```json
    {
        "type": "formulae",
        "operation": "timedelta",
        "variables": [
            {
                "type": "attribute",
                "object_type": "step",
                "object_tag": "step_0",
                "object_attribute": "completed_at"
            }
        ],
        "options": {"units": {"days": 1, "hours": 2, "minutes": 30}, "subtract": false},
    }
    ```
    
- Subtract time delta from a step’s completed_at timestamp
    
    ```json
    {
        "type": "formulae",
        "operation": "timedelta",
        "variables": [
            {
                "type": "attribute",
                "object_type": "step",
                "object_tag": "step_0",
                "object_attribute": "completed_at"
            }
        ],
        "options": {"units": {"days": 1, "hours": 2, "minutes": 30}, "subtract": true},
    }
    ```