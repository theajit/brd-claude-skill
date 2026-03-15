# bulk_update_child_workflow_status_v2

Allowed on events: all
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: async

# `bulk_update_child_workflow_status_v2`

## Description

This action bulk updates the status of all related **workflows** associated with the current workflow based on the given child workflow kind (`kind_tag`), related objects, and the desired `status`.

It should be used when there is a need to propagate status updates across related workflows of a particular kind within a parent-child relationship structure.

---

## Allowed on events

- `all`

---

## Params

| Param | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | string | ✅ | The status tag to set on all matching child workflows. |
| `kind_tag` | string | ✅ | The workflow kind tag used to filter and target the child workflows that should be updated. |
| root_object_reference | string | ✅ | To get the direct linked object to workflow |
| relation_path | list[string] | ❌ | To fetch the WFs which are linked with related objects |
| `lock_steps_on_workflow` | bool | ❌ | Optional parameter to lock ALL steps on workflows. Set to false if not provided. |

---

## Important Information about Parameters

- The `status` must exist as a valid `WorkflowStatus`.
- The `kind_tag` must point to a valid `WorkflowKind`.
- The given `status` must be a valid status for the specified `kind_tag` — otherwise, the action will raise a validation error.
- relation_path: each value in list should follow the regex pattern: `*r*"^[a-zA-Z][a-zA-Z_]*$"`

---

## Associated Error Codes

| Error Code | Description |
| --- | --- |
| `invalid_workflow_status` | The provided `status` tag does not exist in the system. |
| `invalid_workflow_kind` | The provided `kind_tag` does not correspond to any existing workflow kind. |
| `invalid_workflow_status` | The `status` is not a valid status option for the specified workflow kind. |

---

## Caveats

- This action **only affects child workflows** of the current workflow.
- No workflows will be updated if no matching child workflows are found.

---

## Example

### Use Case

A parent workflow of kind `onboarding_master` has child workflows of kind `employee_background_check`. Once the parent reaches a certain step, the statuses of all child workflows should be updated to `completed`.

### Config

```json
{
    "name": "bulk_update_child_workflow_status_v2",
    "params": {
        "status": "completed",
        "kind_tag": "employee_background_check"
        "root_object_reference": "entity",
        "relation_path": ["entity", "engagements"],
        "lock_steps_on_workflow": true // Optional Parameter
    }
}

```

---