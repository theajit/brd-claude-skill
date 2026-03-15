# change_third_party_user_access

Dependency: invite user
Same Process / Cross Process: same_process

<aside>
❗

This event will only allow the `send_notification` action, please make sure you’re not using any other action with this event.

</aside>

# Description

- Event triggered on change of third party user access on any workflow.
- A separate event is sent for each user that’s been provided access.

<aside>
💡

Note: This event is processed in async.

</aside>

## Structure

- `name` → `change_third_party_user_access`

<aside>
💡

No extra params are needed

</aside>

## Metadata

- user_email
    - type: string
    - Email of the user that was invited
    - This email can be used in `send_notification` action
- dynamic_groups
    - type: array of strings
    - Dynamic groups in which user was added
- action
    - Signifies if the user was added or removed
    - type: enum (added/removed)

## Usage

Used for configuring emails to invite users.

```json
{
  "event_rules": [
    {
      "events": [
        {
          "name": "change_third_party_user_access"
        }
      ],
      "rules": [
        {
          "name": "send_invite_user_action",
          "conditions": {},
          "actions": [
            {
              "name": "send_notification",
              "params": {
                "template": "email_template_slug",
                "to_emails": {
                  "type": "event",
                  "value": "user_email"
                },
                "cc_emails": {
                  "type": "value",
                  "value": [
                    "john.doe@gmail.com"
                  ]
                },
                "bcc_emails": {
                  "type": "value",
                  "value": [
                    "john.doe@gmail.com",
                    "jane.doe@gmail.com"
                  ]
                },
                "reply_to_field": "some_file_field_tag",
                "steps_to_include": [
                  "some_step_tag"
                ]
              }
            }
          ]
        }
      ]
    }
  ]
}
```

## Examples

- Accessing user email from event to send notification when user is added
    
    ```json
    {
      "event_rules": [
        {
          "events": [
            {
              "name": "change_third_party_user_access"
            }
          ],
          "rules": [
            {
              "name": "send_invite_user_action",
              "conditions": {
                   "left": {
                       "type": "event",
                       "value": "user_email"
                   },
                   "operator": "eq",
                   "right": {
                       "type": "value",
                       "value": "added"
                   }
              },
              "actions": [
                {
                  "name": "send_notification",
                  "params": {
                    "template": "email_template_slug",
                    "to_emails": {
                      "type": "event",
                      "value": "user_email"
                    },
                    "cc_emails": {
                      "type": "value",
                      "value": [
                        "john.doe@gmail.com"
                      ]
                    },
                    "bcc_emails": {
                      "type": "value",
                      "value": [
                        "john.doe@gmail.com",
                        "jane.doe@gmail.com"
                      ]
                    },
                    "reply_to_field": "some_file_field_tag",
                    "steps_to_include": [
                      "some_step_tag"
                    ]
                  }
                }
              ]
            }
          ]
        }
      ]
    }
    ```