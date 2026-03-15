# bulk_status_update_data_object_workflows

Allowed on events: submit_step
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: async

Description

This action updates the status of **workflows related to a given data object** (record) based on a specified relationship path and target status mapping. It is typically used to bulk transition linked workflows into new states based on data object associations.Allowed on events

---

- `submit_step`

---

## Params

| Param | Type | Required | Description |
| --- | --- | --- | --- |
| `data_object_reference` | string | ✅ | The object reference string pointing to the record whose related workflows will be updated. |
| `rel_paths_status_map` | dict<string, string> | ✅ | A mapping where the key is the relationship path (e.g., `child_workflows.approvals`) and the value is the status tag to apply to those related workflows. |
| `lock_steps_on_workflow` | bool | ❌ | Optional flag to lock all steps in the workflows being updated. Defaults to `false`. |

---

## Important Information about Parameters

- To understand how to use the `rel_paths_status_map`  parameter, please see the documentation for `bulk_status_update_data_object` in the following notion
    - [Examples](bulk_status_update_data_object%2019723941d69980cd9f0dc05d0f4bc9e3.md)

---

## Associated Error Codes

| Error Code | Description |
| --- | --- |
| `invalid_workflow_status` | One or more provided status tags in `rel_paths_status_map` do not exist. |
| `invalid_data_object_reference` | The `data_object_reference` does not correspond to any known object. |
| `invalid_relationship_path` | The relationship path does not resolve to a set of workflows. |

---

## Caveats

- This action only updates **related workflows** based on relationship paths from the target object.
- If a relationship path resolves to no workflows, **no update** occurs for that path.
- ENSURE THAT the status provided is a valid allowed status for the target workflow kinds in the relationship
    - The action attempts to update all linked workflows based on path to the desired status
    - If any of the workflows for a particular kind in the related hierarchy do not support the status in it’s workflow kind definition, it will throw a CX error

---

## Example

### Config

---

```json
{
  "name": "bulk_status_update_data_object_workflows",
  "params": {
    "data_object_reference": "kyc",
    "rel_paths_status_map": {
      "shareholders": "inactive",
      "directors": "inactive"
    },
    "lock_steps_on_workflow": true // Optional param
  }
}

```