# deregister_screening_requests

Allowed on events: all
Available in Studio: Yes
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: async

# **Screen Entity Deregister Action**

The screen_entity_deregister action allows you to deregister entities from ongoing screening processes. This action is useful when you need to stop monitoring specific entities that were previously registered for screening.

## **Action Configuration**

```json
{
    "name": "deregister_screening_requests",
    "params": {
        "tag": "screening_field_tag"
    }
}
```

**Action Parameters**

- **tag** *(string, required)*
- The tag of the screening field from which to deregister entities
- Must reference a field of type SCREENING

## **Examples**

### **Example: Basic Deregistration**

This example shows how to deregister entities when a specific field is updated:

```json
{
    "event_rules": [
        {
            "events": [
                {
                    "name": "save_response",
                    "on_tag": "status_field" // on save some field
                }
            ],
            "rules": [
                {
                    "name": "deregister_on_status_change", // run deregistration action
                    "actions": [
                        {
                            "name": "deregister_screening_requests", // action name
                            "params": {
                                "tag": "customer_screening" // screening type field tag
                            }
                        }
                    ]
                }
            ]
        }
    ]
}
```

## **Important Notes**

- The field referenced by tag must be of type SCREENING. The action will fail validation if the field type is incorrect.
- The action will automatically deregister:
    - **Multiple request IDs stored in the screening field**
    - Handle a mix of valid and invalid request IDs
    - Handle empty or non-existent request IDs
- The deregistration process is asynchronous and triggered through a task queue.
- The action is not supported during batch imports.

## **Error Handling**

The action will validate:

- The presence of the required tag parameter
- The existence of the field tag in the configuration
- The field type (must be SCREENING)

If any of these validations fail, an appropriate error message will be returned during the configuration validation phase.

## **Best Practices**

- Always verify that the screening field tag exists and is correctly typed before configuring the action.
- Consider adding conditions to your rules to ensure deregistration only occurs under specific circumstances.
- Monitor the task queue and logs to ensure deregistration requests are processed successfully.