# manual_integration_trigger

Categrory By event on: Field
Same Process / Cross Process: same_process

# Description

<aside>
🚨

This event should only trigger `schedule_integration` action. In future configuring non-integration action on this event will lead to configuration error.

</aside>

On platform, we allow supporting users to trigger integration manually by clicking on button associated with integration field. This event will trigger whenever that button is clicked on and based on if event is configured, integration will be triggered.

## Usage

```json
{
  "event_rules": [
    {
      "events": [
        {
            "name": "manual_integration_trigger",
            "on_tag": "<integration_field_tag>"
        }
      ],
      "rules": [
        {
          "name": "trigger_integration_manually",
          "actions": [
            {
              "name": "schedule_integration",
              "params": {
                 "tag": "<integration_field_tag>",
                 "api_key_map": {...}
              },
              "order": 1
            }
          ]
        }
      ]
    }
  ]
}
```

## Validations

[ECA_VAL_1216](https://www.notion.so/ECA_VAL_1216-13d23941d699810e8e17c3ab61192e13?pvs=21)

[ECA_VAL_1217](https://www.notion.so/ECA_VAL_1217-13d23941d699811baf1cdd330efeeed1?pvs=21)