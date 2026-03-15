# cross_process_save_response_v2

Allowed on events: all
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: async

# Description

<aside>
💡

Existing action is intentionally not modified here because it can introduce breaking changes which might impact clients in production.

</aside>

This action is alternative of `cross_process_save_response` action. Difference between existing action and new action is how underlying logic works to transfer value from source process to target process.

## Allowed on events

This action is allowed on all events

## Syntax

[Parameters](Parameters%202b223941d69980ddaa14e2516adebac8.csv)

## Associated error codes

All error codes associated with `cross_process_save_response` action are associated with this action too.

## Caveats

# Examples

- Replace
    
    ```jsx
    {
        "name": "cross_process_save_response_v2",
        "params": {
            "related_processes": {
                "kind": "parent_kind_a",
                "level": 1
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
        "name": "cross_process_save_response_v2",
        "params": {
            "related_processes": {
                "kind": "parent_kind_a",
                "level": 1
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
        "name": "cross_process_save_response_v2",
        "params": {
            "related_processes": {
                "kind": "parent_kind_a",
                "level": 1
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