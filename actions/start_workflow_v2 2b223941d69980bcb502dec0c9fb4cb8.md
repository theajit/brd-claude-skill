# start_workflow_v2

Allowed on events: all
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: complete_start_workflow
Sync or Async: async

# Description

<aside>
💡

This action does not support duplicate check when creating workflows.

</aside>

This action is used to create un-related workflows in bulk. This action is an alternative to run `start_workflow` action in bulk.

## Allowed on events

This action is allowed on all events.

## Params

[Parameters](Parameters%202b223941d6998012afcae46fb041e779.csv)

## Associated error codes

[ECA_VAL_1001](https://www.notion.so/ECA_VAL_1001-13d23941d69981d1b4d4c6a576eb988c?pvs=21)

## Caveats

- Duplicate check is not executed when workflows are created
- This action triggers an async event when all the workflows has been either created or failed.

# Associated Event

[complete_start_workflow](https://www.notion.so/complete_start_workflow-2b223941d69980c4bc8fffd4998a8212?pvs=21)

# Examples

- Create one workflow
    
    ```jsx
    {
         "name": "start_workflow_v2",
         "params": {
             "kind": "engagement",
             "name": {
                 "type": "one",
                 "fact": {
                     "type": "attribute",
                     "object_type": "response",
                     "object_tag": "name_field",
                     "object_attribute": "answer"
                 }
             },
             "field_values": {
                 "engagement_country": {
                     "type": "one",
                     "fact": {
    		                 "type": "attribute",
    		                 "object_type": "response",
    		                 "object_tag": "engagement_country_field",
    		                 "object_attribute": "answer"
    		             }
                 } 
             },
             "data_object_reference_to_objects": {
                 "entity": {
                     "type": "data_object_reference",
                     "value": "entity"
                 }
             }
         }
    }
    ```
    
- Create workflows in bulk
    
    ```json
    {
         "name": "start_workflow_v2",
         "params": {
             "kind": "engagement",
             "name": {
                 "type": "many",
                 "fact": {
                     "type": "attribute",
                     "object_type": "response",
                     "object_tag": "name_field",
                     "object_attribute": "answer"
                 }
             },
             "field_values": {
                 "engagement_country": {
                     "type": "many",
                     "fact": {
    		                 "type": "attribute",
    		                 "object_type": "response",
    		                 "object_tag": "engagement_country_field",
    		                 "object_attribute": "answer"
    		             }
                 } 
             },
             "data_object_reference_to_objects": {
                 "entity": {
                     "type": "data_object_reference",
                     "value": "entity"
                 }
             }
         }
    }
    ```