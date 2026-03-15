# complete_start_workflow

Categrory By event on: Workflow
Dependency: start_workflow_v2
Same Process / Cross Process: same_process

# Description

This event is triggered when task for `start_workflow_v2` action completes. This is an async event fired when payload for workflows creation is marked one of following:

- `failed`
    - In this case, usually an exception should be logged on engineering or CX sentry
- `created`

## Structure

In order to define this event in config, use following configuration.

```jsx
{
    "name": "complete_start_workflow",
    "extra": {
        "kind_tag": "<workflow_kind_tag>"
    }
}
```

## Usage

This event when fired exposes some metadata with it, which can then be used in actions & rules. Metadata exposed:

- `workflows_created`
- `workflows_failed`

All of these metadata can be accessed in rule configuration using `event` fact type.

## Examples

- Save number of workflows created in a field
    
    ```jsx
    {
         "events": [
             {
                 "name": "complete_start_workflow",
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
    
- Save number of workflows failed in a field
    
    ```jsx
    {
         "events": [
             {
                 "name": "complete_start_workflow",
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
    

## References

[Event](https://www.notion.so/Event-16023941d699800a9f9ac12114ff71ff?pvs=21)

[start_workflow_v2](https://www.notion.so/start_workflow_v2-2b223941d69980bcb502dec0c9fb4cb8?pvs=21)