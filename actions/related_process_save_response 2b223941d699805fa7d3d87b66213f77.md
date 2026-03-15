# related_process_save_response

Allowed on events: all
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: async

# Description

This action is an alternative of `cross_process_save_response` action for data object workflows. Since there is no parent child relationship between workflows, identifying related processes requires leveraging connection with records to identify related processes.

## Allowed on events

This action is allowed on all events.

## Params

[Parameters](Parameters%202b223941d6998038b787f15ba35ee856.csv)

## Associated error codes

All error codes associated with `cross_process_save_response` action are associated with this action too.

## Caveats

# Associated Action

[cross_process_save_response](cross_process_save_response%2014723941d69980e193d6e6024cb50291.md)

# Examples

- Replace
    
    ```jsx
    {
        "name": "related_process_save_response",
        "params": {
            "related_processes": {
                "kind_tag": "parent_kind_a",
                "root_object_reference": "root"
            },
            "source": {
                "type": "attribute",
                "object_tag": "sg0step0field0",
                "object_type": "response",
                "object_attribute": "answer"
            },
            "target": {
                "tag": "sg0step0field0",
                "attr": "answer"
            },
            "aggregation_policy": "replace"
        },
        "order": 1
    }
    ```
    
- Join
    
    ```jsx
    {
        "name": "related_process_save_response",
        "params": {
            "related_processes": {
                "kind_tag": "parent_kind_a",
                "root_object_reference": "root"
            },
            "source": {
                "type": "attribute",
                "object_tag": "sg0step0field0",
                "object_type": "response",
                "object_attribute": "answer"
            },
            "target": {
                "tag": "sg0step0field0",
                "attr": "answer"
            },
            "aggregation_policy": "join"
        },
        "order": 1
    }
    ```
    
- Sum
    
    ```jsx
    {
        "name": "related_process_save_response",
        "params": {
            "related_processes": {
                "kind_tag": "parent_kind_a",
                "root_object_reference": "root"
            },
            "source": {
                "type": "attribute",
                "object_tag": "sg0step0field0",
                "object_type": "response",
                "object_attribute": "answer"
            },
            "target": {
                "tag": "sg0step0field0",
                "attr": "answer"
            },
            "aggregation_policy": "sum"
        },
        "order": 1
    }
    ```