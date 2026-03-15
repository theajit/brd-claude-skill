# delink_workflow

Allowed on events: all
Available in Studio: Yes
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: sync

# Description

This action allows to delink workflows in parent-child relationship.

## Allowed on events

This action is allowed on all events.

## Params

[Parameters](Parameters%2027023941d6998011bcd1c2dda0503e7d.csv)

## Associated error codes

## Caveats

# Examples

- Delink parent workflow
    
    <aside>
    🚨
    
    This action expects that event metadata contains `workflow_id`, in case of SCRM implementation, this would be `archive_workflow` event.
    
    </aside>
    
    ```json
    {
        "name": "delink_workflow",
        "params": {
            "relation_type": "child", // current workflow is child
            "workflow": {
                "type": "event",
                "value": "workflow_id"
            }
        }
    }
    ```
    
- Delink child workflow
    
    <aside>
    🚨
    
    This action expects that event metadata contains `workflow_id`, in case of SCRM implementation, this would be `archive_workflow` event.
    
    </aside>
    
    ```json
    {
        "name": "delink_workflow",
        "params": {
            "relation_type": "parent", // current workflow is parent
            "workflow": {
                "type": "event",
                "value": "workflow_id"
            }
        }
    }
    ```