# invite_third_party_users

Allowed on events: all
Available in Studio: Yes
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: sync

# Description

## Allowed on events

No limitation

## Params

- `emails`
    - fact
    - mandatory
    - Can be values from either an array field or an email field
- `dynamic_group_names`
    - string
    - mandatory
- `language`
    - fact expression
    - option

## Associated error codes

- `ECA_VAL_1212`
- `ECA_VAL_1214`

## Caveats

N/A

# Examples

```json
"actions": [
    {
        "name": "invite_third_party_users",
        "params": {
            "emails": [
                {
                    "type": "attribute",
                    "object_tag": "<field_tag>",
                    "object_type": "response",
                    "object_attribute": "answer",
                }
            ],
            "dynamic_group_names": ["requestor"],
            "language": {
                "type": "attribute",
                "object_tag": "<field_tag_where_language_code_is_stored>",
                "object_type": "response",
                "object_attribute": "answer"
            },
        },
        "order": 1,
    }
],
```

- To assign the access to the existing object upon invite
    
    [**Object Instance level access | for dynamic groups (In Hierarchy)**](https://www.notion.so/Object-Instance-level-access-for-dynamic-groups-In-Hierarchy-1d823941d699804fa03acd19fc2c836f?pvs=21)