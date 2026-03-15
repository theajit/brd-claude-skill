# field_values

Mandatory?: Yes
Type: object

This attribute is used to define how field responses in new workflows should be populated. This attribute is a key-value pair where key is field tag of workflow kind referred by `kind` attribute and value is a `OneOrManyFactExpression`

### Examples

- For `one` fact expression
    
    ```jsx
    {
        "field_values": {
            "field_tag_0": {
                "type": "one",
                "fact": {
                    "type": "attribute",
                    "object_type": "response",
                    "object_tag": "text_field_tag",
                    "object_attribute": "answer"
                }
            }
        }
    }
    ```
    
- For `many` fact expression
    
    ```jsx
    {
        "field_values": {
            "field_tag_0": {
                "type": "many",
                "fact": {
                    "type": "attribute",
                    "object_type": "response",
                    "object_tag": "array_field_tag",
                    "object_attribute": "answer"
                }
            }
        }
    }
    ```