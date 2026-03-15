# select_data_object

Categrory By event on: Field
Same Process / Cross Process: same_process

# Description

This event is triggered when a new selection is made in `data_objects_selection_table` field.

## Structure

```jsx
{
	"name": "select_data_object",
	"on_tag": "field_tag"
}
```

<aside>
💡

This event can only be configured on fields of type: [Data objects selection table](https://www.notion.so/Data-objects-selection-table-2b223941d69980c1ad60ce25d5d7b8a8?pvs=21) 

</aside>

## Usage

## Examples

- Save an attribute of the selected object into a field
    
    ```jsx
    {
      "events": [
        {
          "name": "select_data_object",
          "on_tag": "select_object"
        }
      ],
      "rules": [
        {
          "name": "inherit data object attribute",
          "actions": [
            {
              "name": "save_response",
              "params": {
                "tag": "text_field",
                "attr": "answer",
                "value": {
                  "type": "data_object_reference",
                  "value": "eng_ref",
                  "relation_path": "function_one",
                  "data_attribute": "func"
                }
              }
            }
          ]
        }
      ]
    }
    ```