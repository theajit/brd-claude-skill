# create_child_workflows

Categrory By event on: Workflow
Dependency: create_child_workflow_v2
Same Process / Cross Process: same_process

# Description

This event is triggered when task for `create_child_workflow_v2` action completes. This is an async event fired when payload for child workflows creation is marked one of following:

- `failed`
    - In this case, usually an exception should be logged on engineering or CX sentry
- `created`
- `duplicate`

## Structure

In order to define this event in config, use following configuration.

```jsx
{
    "name": "create_child_workflows",
    "extra": {
        "kind_tag": "<child_workflow_kind_tag>"
    }
}
```

## Usage

This event when fired exposes some metadata with it, which can then be used in actions & rules. Metadata exposed:

- `workflows_created`
- `workflows_duplicate`
- `workflows_failed`

All of these metadata can be accessed in rule configuration using `event` fact type.

## Examples

- Save number of workflows created in a field
    
    ```jsx
    {
         "events": [
             {
                 "name": "create_child_workflows",
                 "extra": {
                     "kind_tag": "components"
                 }
              }
         ],
         "rules": [
             {
                 "name": "save_count_of_workflows_created",
                 "actions": [
                     {
                         "name": "save_response",
                         "params": {
                             "tag": "workflows_created_field",
                             "attr": "answer",
                             "value": {
                                 "type": "event",
                                 "value": "workflows_created"
                             }
                         }
                     }
                 ]
             }
         ]
     }
         
    ```
    
- Save number of duplicate workflows in a field
    
    ```jsx
    {
         "events": [
             {
                 "name": "create_child_workflows",
                 "extra": {
                     "kind_tag": "components"
                 }
              }
         ],
         "rules": [
             {
                 "name": "save_count_of_duplicate_workflows",
                 "actions": [
                     {
                         "name": "save_response",
                         "params": {
                             "tag": "workflows_duplicate_field",
                             "attr": "answer",
                             "value": {
                                 "type": "event",
                                 "value": "workflows_duplicate"
                             }
                         }
                     }
                 ]
             }
         ]
     }
         
    ```
    
- Save number of workflows failed in a field
    
    ```jsx
    {
         "events": [
             {
                 "name": "create_child_workflows",
                 "extra": {
                     "kind_tag": "components"
                 }
              }
         ],
         "rules": [
             {
                 "name": "save_count_of_workflows_failed",
                 "actions": [
                     {
                         "name": "save_response",
                         "params": {
                             "tag": "workflows_failed_field",
                             "attr": "answer",
                             "value": {
                                 "type": "event",
                                 "value": "workflows_failed"
                             }
                         }
                     }
                 ]
             }
         ]
     }
         
    ```
    
- Unlock step on completion of `create_child_workflow_v2` action
    
    ```jsx
    {
         "events": [
             {
                 "name": "create_child_workflows",
                 "extra": {
                     "kind_tag": "components"
                 }
              }
         ],
         "rules": [
             {
                 "name": "unlock_step_on_completion_of_action",
                 "actions": [
                     {
                         "name": "update_step_lock",
                         "params": {
                             "tag": "review_components_step",
                             "is_locked": {
                                 "type": "value",
                                 "value": false
                             }
                         }
                     }
                 ]
             }
         ]
     }
         
    ```
    

## References

[create_child_workflow_v2](https://www.notion.so/create_child_workflow_v2-23923941d69980d394adc51298bc2631?pvs=21)

[Event](https://www.notion.so/Event-16023941d699800a9f9ac12114ff71ff?pvs=21)