# User Information

Description: It is used to access user information within workflow.
Shorthand Support: No
Type: user_info

<aside>
ℹ️

This fact can be used to fetch workflow creator’s name/ email & step submitter’s name & email.

</aside>

# Syntax

```json
{
    "type": "user_info",
    // Use ONLY ONE of user_identifier or user_email
    "user_identifier": {<fact>}, 
    "user_email": {<fact>}
    "attribute": "<attribute>"
}
```

It is defined using three attributes:

- `type`
    - string
    - required
    - It is a fixed value `user_info`
- `attribute`
    - string
    - required
    - It must be one of the following attributes:
        - `name`
        - `email`
        - `first_name`
        - `last_name`
        - `scim_external_id`
        - `scim_managed_user`
        - `division`
        - `department`
        - `organization`
        - `cost_center`
        - `title`
        - `employee_number`
        - `manager_id`
        - `manager_email`
        - `manager_name`
        - `manager_first_name`
        - `manager_last_name`
        - `manager_scim_external_id`
        - `manager_scim_managed_user`
    - Can also be an attribute name as defined in Admin Panel → SCIM → Custom SCIM Attribute Configs
        - See [this section](https://www.notion.so/SCIM-V2-1d923941d69980479548eb34534529f2?pvs=21) for more info on custom scim attribute configuration
- `user_identifier`
    - fact
    - required if `user_email` not provided
    - Evaluated fact should return user id for which we need to fetch information.
- `user_email`
    - fact
    - required if `user_identifier` not provided
    - Evaluated fact should return email of user for which we need to fetch information.

# Validations

[ECA_VAL_1002](https://www.notion.so/ECA_VAL_1002-13d23941d69981bca4feec37fcf66939?pvs=21)

[ECA_VAL_1265](https://www.notion.so/ECA_VAL_1265-24c23941d699808bb857d338e0875876?pvs=21)

# Examples

- Fetch workflow creator’s name
    
    ```json
    {
        "type": "user_info",
        "user_identifier": {
            "type": "attribute",
            "object_type": "workflow",
            "object_attribute": "created_by_id"
        },
        "attribute": "name"
    }
    ```
    
- Fetch step submitter’s title
    
    <aside>
    ℹ️
    
    If step is not submitted, then this fact will return empty value.
    
    </aside>
    
    ```json
    {
        "type": "user_info",
        "user_identifier": {
            "type": "attribute",
            "object_type": "step",
            "object_tag": "step_tag",
            "object_attribute": "completed_by_id"
        },
        "attribute": "title"
    }
    ```
    
- Fetch attribute using user email
    
    ```json
    {
        "type": "user_info",
        "user_email": {
            "type": "attribute",
            "object_type": "response",
            "object_tag": "email_field",
            "object_attribute": "answer"
        },
        "attribute": "title"
    }
    ```
    
- Fetch Custom SCIM Attribute
    
    <aside>
    💡
    
    Requires the `SCIM_OS3_USE_CUSTOM_SCHEMA_EXTENSION` toggle to be enabled and the custom attribute to be defined in 
    
    </aside>