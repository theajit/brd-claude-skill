# cross_process_save_response

Allowed on events: all
Available in Studio: Yes
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: async

# Description

<aside>
⚠️

It is going to be deprecated in the future. Please consider using data objects instead.

</aside>

This action is used to update field response of a different process. The other process must be related to the process that triggers this action, by one of the below relationships:

- parent
- child
- sibling
    
    <aside>
    💡
    
    Siblings are processes that have at least one common parent process.
    
    </aside>
    

<aside>
💡

This action always performs a push operation. It means that the source workflow can decide when to trigger it. The target workflow can not directly pull data from the source.

</aside>

## Parameters

- Parameters
    - `related_processes`
        - `level`
            - This is a number, representing level (or depth) of related process from current process
            - For getting related processes in parent hierarchy (that is moving up the order), it should be greater than or equal to 1.
            - For getting related processes in child hierarchy (that is moving down the order), it should be less than or equal to -1.
            - For getting related processes that are siblings, use 0
            - It is mandatory.
        - `kind`
            - It is a string.
            - It is mandatory.
    - `source`
        - This is a fact type.
        - It is mandatory.
    - `target`
        - `tag`
            - This is a field tag in target kind.
            - It is mandatory.
        - `attr`
            - Attribute to update for target field response.
            - It is mandatory.
    - `aggregation_policy`
        - This is a string type value.
        - Valid values are: `replace` , `join` & `sum`
        - It is mandatory.
    - `length`
        - This is a number.
        - It is optional.
        - It is used to represent number of files to pick from source field when source field type is multi-file field.
- Other validation checks0
    - When target attribute is either `files` or `attachment` , then source fact should be `attribute` type.
    - A warning will be raised when this action is used. This is because, it may be deprecated in future and we should push config team to use data objects instead.
    - When aggregation policy is sum for cross process save response action, then source value can only be of number (integer / float) type. Refer `invalid_source` error code page.
    - When aggregation policy is sum for cross process save response action, then anything other than `answer` is invalid target attribute. Refer `invalid_target_attribute` error code page.

# Examples

- Replace
    
    <aside>
    💡
    
    Replaces value in target field with the last value received.
    
    </aside>
    
    ```json
    {
        "name": "cross_process_save_response",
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
    
- Sum
    
    <aside>
    💡
    
    Aggregates all value sent to target field by calculating their sum.
    
    </aside>
    
    ```json
    {
        "name": "cross_process_save_response",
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