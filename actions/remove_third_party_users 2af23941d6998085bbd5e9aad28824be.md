# remove_third_party_users

Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: sync

# Description

This action is used to remove the dynamic groups from a user based on the provided params(email, groups) in actions

<aside>
💡

Object level permission(s) are not removed with this

</aside>

## Allowed on events

No restriction

## Params

[Parameters](Parameters%202af23941d6998093a4a4e443f3a2382b.csv)

## Associated error codes

- `ECA_VAL_1212`
- `ECA_VAL_1214`

## Caveats

# Examples

```json
"actions": [
    {
        "name": "remove_third_party_users",
        "params": {
            "emails": [
                {
                    "type": "attribute",
                    "object_tag": "<field_tag>",
                    "object_type": "response",
                    "object_attribute": "answer",
                }
            ],
            "dynamic_group_names": ["requestor"],
            "language": {
                "type": "attribute",
                "object_tag": "<field_tag_where_language_code_is_stored>",
                "object_type": "response",
                "object_attribute": "answer"
            },
        },
        "order": 1,
    }
],
```

# Reference

## How Object Access Revoke Works

- The revocation process closely mirrors how access is granted using `RoleGroupsConfig`, but instead of provisioning access, it systematically removes it by traversing the same configuration.

Process Overview:
`RoleGroupsConfig` relies on three key references for each workflow:

- `object_reference`: The primary object directly associated with the workflow.
- `start_object_from_reference`: The parent or ancestor path used to navigate from the main object.
- `relation_path`: The navigation path to access the target object, either starting from `start_object_from_reference` or directly from the main object if the ancestor is not specified.

For dynamic access provisioning, user groups are created and linked based on these references to ensure that whenever a new object is associated with a workflow, the object(s) should be automatically accessible to the relevant users.

When revoking access, the process first removes a user’s access to the object. If this user holds no other object-specific access within the group, group-level access is also revoked, minimizing compliance risks and preventing unintended future access.

Example:

- If `object_reference` is defined via `RoleGroupsConfig`, the revocation routine identifies the relevant object and its associated dynamic groups. If the object is still linked to other workflows outside the current revocation request, the user’s access is retained; otherwise, access is fully revoked.
- Once a user<>object access is fully revoked across all objects for a group, their group membership is also terminated for security and governance.

- **Caveat:**
In scenarios where the same object is linked to multiple workflows (e.g., WF1 and WF2) and both are governed by identical `RoleGroupsConfig` rules, revoking access from WF1 will only remove the user’s object access, not their overall group access, since the object remains accessible under WF2’s scope.
    
    For example, if `RoleGroupsConfig` includes a sibling access i.e.: grant access to all engagements. When access to a specific engagement is revoked, that revocation applies immediately. However, if additional engagements are later added, standard provisioning processes may inadvertently restore access to previously revoked engagements if not accounted for in configuration governance.