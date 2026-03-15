# set_object_relationship_v2

Allowed on events: all
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: sync

# Description

This action is used to set relationship between objects using root object and associated workflow kind terminology. This terminology is an alternative to parent-child relationship used by `set_object_relationship` action.

## Allowed on events

This action is allowed on all events.

## Params

[Parameters](Parameters%2029d23941d699802aabf6ee0fd24e5f9d.csv)

## Associated error codes

[ECA_VAL_1001](https://www.notion.so/ECA_VAL_1001-13d23941d69981d1b4d4c6a576eb988c?pvs=21)

## Caveats

# Examples

- Sample 1
    
    <aside>
    💡
    
    Setting forward relationship between a site and products linked to supplier object.
    
    </aside>
    
    ```jsx
    {
        "name": "set_object_relationship_v2",
        "params": {
            "data_object": {
                "type": "data_object_reference",
                "value": "site"
            },
            "to_link_objects": {
                "root_object_reference": "supplier",
                "kind_tag": "product",
                "object_reference": "product"
            },
            "relation_name": "items",
            "reverse_relationship": false
        }
    
    }
    ```
    

- Sample 2
    
    <aside>
    💡
    
    Setting reverse relationship between a product and all sites linked to supplier object
    
    </aside>
    
    ```jsx
    {
        "name": "set_object_relationship_v2",
        "params": {
            "data_object": {
                "type": "data_object_reference",
                "value": "product"
            },
            "to_link_objects": {
                "root_object_reference": "supplier",
                "kind_tag": "site",
                "object_reference": "site"
            },
            "relation_name": "product_sites",
            "reverse_relationship": true
        }
    
    }
    ```