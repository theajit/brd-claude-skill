# set_screening_update_event_status

Allowed on events: all
Available in Studio: Yes
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: async

# Description

- This action allows updating the status of monitoring updates referenced by a screening_update_events field

## Allowed on events

- All

## Params

[Parameters](Parameters%2027a23941d69980a29b45ec705ceb7981.csv)

## Associated error codes

[ECA_VAL_1000](https://www.notion.so/ECA_VAL_1000-13d23941d699818cab12f00ef636add1?pvs=21)

[ECA_VAL_1217](https://www.notion.so/ECA_VAL_1217-13d23941d699811baf1cdd330efeeed1?pvs=21)

[ECA_VAL_1270](https://www.notion.so/ECA_VAL_1270-27a23941d6998065b6addc575c442795?pvs=21)

## Caveats

# Examples

- Sample Review workflow for Sayari PEID Monitoring Updates
    - Takes care of initially updating events’ status on workflow creation, and then clears them on workflow completion
    
    ```json
    {
      "kind": {
        "tag": "sayari-peid-review-alerts",
        "name": "Review New Risk Alerts",
        "permissions": {
          "static_groups": {
            "Admin": [
              "add_workflow"
            ]
          },
          "dynamic_groups": {}
        },
        "default_status": "inprogress",
        "available_statuses": [
          "inprogress",
          "_completed",
          "archived:1"
        ]
      },
      "name": "Review New Risk Alerts",
      "states": [],
      "stepgroups": {
        "0": {
          "tag": "monitoring_risk_review",
          "name": "Monitoring Risk Review",
          "steps": {
            "0": {
              "tag": "monitoring",
              "name": "Monitoring",
              "fields": {
                "0": {
                  "tag": "monitoring_updates",
                  "body": "Monitoring Updates",
                  "size": 1,
                  "extra": {
                    "status": [
                      "NOT_REVIEWED",
                      "IN_REVIEW"
                    ],
                    "object_type": "searchrequest",
                    "data_object_mapping": "entity.screening_request_ids",
                    "filter_workflow_created_at_gte": false,
                    "filter_workflow_created_at_lte": true,
                    "filter_status_changed_by_workflow_id": false
                  },
                  "field_type": "screening_update_events"
                }
              },
              "is_filterable": true
            },
            "1": {
              "tag": "evaluate_counterparty",
              "name": "Evaluate Counterparty",
              "fields": {
                "0": {
                  "tag": "decision_field",
                  "body": "Would you like to continue business with this entity?",
                  "size": 1,
                  "options": [
                    {
                      "label": "Yes",
                      "value": "Yes"
                    },
                    {
                      "label": "No",
                      "value": "No"
                    }
                  ],
                  "field_type": "radio",
                  "is_required": true,
                  "is_filterable": true,
                  "required_on_step_submit": true
                }
              },
              "is_filterable": true
            }
          }
        }
      },
      "event_rules": [
        {
          "rules": [
            {
              "name": "Set Monitoring Updates status to In-Review",
              "actions": [
                {
                  "name": "set_screening_update_event_status",
                  "order": 1,
                  "params": {
                    "tag": "monitoring_updates",
                    "status": "IN_REVIEW"
                  }
                }
              ],
              "conditions": {}
            }
          ],
          "events": [
            {
              "name": "create_workflow"
            }
          ]
        },
        {
          "rules": [
            {
              "name": "Set Monitoring Updates Status to Cleared and Complete WF",
              "actions": [
                {
                  "name": "set_screening_update_event_status",
                  "order": 1,
                  "params": {
                    "tag": "monitoring_updates",
                    "status": "CLEARED"
                  }
                },
                {
                  "name": "update_workflow_v2",
                  "order": 2,
                  "params": {
                    "status": {
                      "type": "value",
                      "value": "Completed"
                    }
                  }
                }
              ],
              "conditions": {}
            }
          ],
          "events": [
            {
              "name": "submit_step",
              "on_tag": "evaluate_counterparty"
            }
          ]
        }
      ],
      "static_groups": [
        "Admin"
      ],
      "mentions_template": "mentions",
      "generated_by_design_studio": true,
      "update_inprogress_workflows": true
    }
    ```