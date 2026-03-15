# name_step_version

Allowed on events: submit_step
Available in Studio: Yes
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: sync

# Description

- Params
    - `tag`
        - string
        - required
        - Must be a valid step tag
    - `label`
        - string
        - required
    - `color`
        - string
        - required
        - valid values:
            - red
            - amber
            - green
            - blue
            - grey
- Other validation checks
    - This action should only be configured for the `submit_step` event hence the associated `event` to this action must be `submit_step` event
    - `tag` must be same as the associated `event`'s `on_tag` attribute

## Allowed on events

## Associated error codes

# Examples

```json
    {
        "name": "name_step_version",
        "params": {
            "tag": "step_tag",
            "label": "version 1",
            "color": "red"
        }
    }

```