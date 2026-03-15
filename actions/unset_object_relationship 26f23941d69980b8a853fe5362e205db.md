# unset_object_relationship

Allowed on events: all
Available in Studio: Yes
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: sync

# Description

This action is used to remove relationship between two existing objects. Relationship between two objects can be of following types:

- one-to-one
- foreign key
- many-to-many

On contrary to `set_object_relationship` , this action only accepts forward relation name.

## Allowed on events

This action is allowed on all events.

## Params

[Parameters](Parameters%2026f23941d69980f6bbbbf7e9ae4aaf55.csv)

## Associated error codes

[ECA_VAL_1001](https://www.notion.so/ECA_VAL_1001-13d23941d69981d1b4d4c6a576eb988c?pvs=21)

## Caveats

- This action is mostly useful along with archive workflow event.

# Examples

- Unset relationship between site and product object when product is archived.
    
    NOTE: This requires event to be `archive_workflow` event which has mapping of object references in archived workflow under `object_references` metadata.
    
    ```json
    {
        "name": "unset_object_relationship",
        "params": {
            "data_object": {
                "type": "data_object_reference",
                "value": "site"
            },
            "relation_name": "items",
            "object_to_unset": {
                "type": "event",
                "value": "object_reference_mapping.product"
            }
        }
    }
    ```