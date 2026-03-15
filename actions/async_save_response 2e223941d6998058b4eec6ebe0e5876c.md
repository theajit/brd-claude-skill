# async_save_response

Allowed on events: all
Available in Studio JSON editor: Yes
Deprecated?: No
Sync or Async: async

# Description

<aside>
⚠️

It is advised not to use this action anywhere except for Sayari Screening Profile. Once Sayari starts creating screening profiles on their end, **this action will be removed**.

</aside>

This is used to save response in a field in async manner.

- Params
    - `tag` (field)
        - string
        - required
        - This should be a valid field tag
    - `attr`
        - string
        - required
        - answer / attachment / files
    - `value`
        - It is of `fact` type.
        - It is required
        - [Fact definition structure](https://www.notion.so/Fact-definition-structure-d71ca959827c4d82ac6966586f52c1d2?pvs=21)
    - `aggregate_by`
        - string
        - optional
        - Valid values:
            - `replace`
            - `append`
            - `prepend`
            
            <aside>
            💡 This is used for modifying `files` for multi-file fields
            
            </aside>
            
    - `length`
        - integer
        - optional
        - Should be greater than 0
        
        <aside>
        💡 It is used for slicing `files` for multi-file fields
        
        </aside>
        

## Allowed on events

This is allowed on all events.

# Caveats

<aside>
💡

All the caveats of `save_response` action is applicable to this action.

</aside>

- Context for this action is not calculated when action is scheduled, instead it is generated when async action is executed.
- When running in background, this action will execute rule chain associated with `save_response` event of the field configured.
    - Due to this, it can cause cycle when executing action in async manner. Config team should ensure that cycles are not created when using this action.
- When action execution is completed, a `step updated` prasaran event is fired to ensure platform can refresh step view.

# Examples

### Inheritance

```json
{
    "name": "async_save_response",
    "params": {
        "tag": "sg0step0fieldO",
        "attr": "answer",
        "value": {
            "type": "attribute",
            "object_type": "field",
            "object_tag": "sg0step1field0",
            "object_attribute": "answer"
        }
    },
    "order": 1
 }
```

### Reduction

```json
{
  "name": "async_save_response",
  "params": {
    "tag": "sg0step0fieldO",
    "attr": "answer",
    "value": {
      "type": "formulae",
      "operation": "sum",
      "variables": [
        {
          "type": "attribute",
          "object_type": "response",
          "object_tag": "sg0step1field0",
          "object_attribute": "answer"
        },
        {
          "type": "attribute",
          "object_type": "response",
          "object_tag": "sg0step1field1",
          "object_attribute": "answer"
        },
        {
          "type": "attribute",
          "object_type": "response",
          "object_tag": "sg0step1field2",
          "object_attribute": "answer"
        }
      ]
    }
  },
  "order": 2
}
```

### Attachment Inheritance

```json
{
    "name": "async_save_response",
    "params": {
        "tag": "sg0step0fieldO",
        "attr": "attachment",
        "value": {
            "type": "attribute",
            "object_type": "field",
            "object_tag": "sg0step1field0",
            "object_attribute": "attachment"
        }
    },
    "order": 3
 }
```