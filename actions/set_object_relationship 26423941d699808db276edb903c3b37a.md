# set_object_relationship

Allowed on events: all
Available in Studio: Yes
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: sync

<aside>
🚨

This action is slow in performance, use it wisely.

</aside>

# Description

This action is used to link existing objects with an object via object relationship such as:

- one to one
- many to many
- foreign key

## Allowed on events

This action is allowed on all events.

## Params

[Parameters](Parameters%2026423941d69980018183c99245546a14.csv)

## Associated error codes

[ECA_VAL_1001](https://www.notion.so/ECA_VAL_1001-13d23941d69981d1b4d4c6a576eb988c?pvs=21)

## Caveats

- Kind tag existence check is not done as part of workflow definition validation.
- `relation_name` validation check is not done as part of workflow definition validation. It is checked at runtime and error is sent to CX sentry if invalid relation name is provided. For more details refer `relation_name` parameter [doc](relation_name%2026423941d6998082807fe25d3f855311.md).
- If action is unable to identify object represented by `object` parameter config, then an error is logged on to CX sentry. It is expected that this action should only be called when object are mapped to workflows at both related and current workflow level.
- If action is not adding any new entry in the object relationship, then no updates are performed on the data objects.

# Examples

- SCRM (linking site to products)
    
    Here we are assuming object schema as mentioned [here](relation_name%2026423941d6998082807fe25d3f855311.md). This action will link all products linked with child product workflows of site workflow with site object linked to site workflow via relation `products`
    
    ```json
    {
        "name": "set_object_relationship",
        "params": {
    		    "object": {
    		        "type": "data_object_reference",
    		        "value": "site"
    		    },
    		    "to_link_objects": {
    		        "workflows": {
    		            "kind": "product",
    		            "level": -1
    		        },
    		        "object_reference": "product"
    		    },
    		    "relation_name": "products",
    		    "reverse_relationship": false
    	  },
    	  "order": 2
    }
    
    ```
    
- SCRM (linking new product to sites)
    
    Here it is expected that `site` object has defined many to many relationship with `product` object type where reverse relationship name is `item_sites`. This action is executed from product workflow after product object is created.
    
    ```json
    {
        "name": "set_object_relationship",
        "params": {
    		    "object": {
    		        "type": "data_object_reference",
    		        "value": "product"
    		    },
    		    "to_link_objects": {
    		        "workflows": {
    		            "kind": "site",
    		            "level": 1
    		        },
    		        "object_reference": "site"
    		    },
    		    "relation_name": "item_sites",
    		    "reverse_relationship": true
    	  },
    	  "order": 2
    }
    
    ```