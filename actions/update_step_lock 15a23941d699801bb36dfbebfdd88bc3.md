# update_step_lock

Allowed on events: all
Available in Studio: Yes
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: update_step_lock
Sync or Async: sync

# Description

- This action can be used to lock / unlock a step.

<aside>
🚫

This action can not be used in a workflow config that already has some `dependent_steps` configured. 

Using `dependent_steps` and `update_step_lock` in the same workflow config will cause an error on config deployment 

</aside>

This action has following parameters:

- `tag`
    - string / text
    - required
    - This should be a valid step tag

## Usage suggestion

- This should preferably be used without conditions and the `is_locked` param should evaluate to the desired lock state.
- If used with conditions, you will have to create two rules, one for locking and another for unlocking.

## Associated error codes

[ECA_VAL_1244](https://www.notion.so/ECA_VAL_1244-15a23941d69980cfa19dd38124b2bd6e?pvs=21) 

# Examples

```json
{
    "name": "update_step_lock",
    "params": {
        "tag": "sg0step1",
        "is_locked": {
            "type": "jinja", 
            "value": "{{ root.fields.field_1.response.answer == 'True' }}"
        }
    },
    "order": 1
}
```