# screening_initiated

Categrory By event on: Field
Dependency: screen_entity, screen_related_workflows
Same Process / Cross Process: same_process

# Description

- Triggered when a screening action - either `screen_entity` or `screen_related_workflows` has initiated Screening Requests.
- Includes metadata on which action triggered it and how many Screening Requests the action will be initiating.

## Structure

- `source_action` → name of action that sent the event. Either `screen_entity` or `screen_related_workflows`
- `search_request_count` → integer that represents the count of the search_requests initiated by that action.

## Usage

```jsx
{
  "event_rules": [
    {
      "events": [
        {
          "name": "screening_initiated",
          "on_tag": "<screening_field_tag>"
        }
      ],
      "rules": [
        {
          "name": "save_screen_entity_count",
          "actions": [
            {
              "name": "save_response",
              "params": {
                "tag": "screen_entity_expected_count",
                "attr": "answer",
                "value": {
                  "type": "event",
                  "value": "search_request_count"
                }
              }
            }
          ],
          "conditions": {
            "all": [
              {
                "left": {
                  "type": "event",
                  "value": "source_action"
                },
                "operator": "eq",
                "right": {
                  "type": "value",
                  "value": "screen_entity"
                }
              }
            ]
          }
        },
        {
          "name": "save_screen_related_workflows_count",
          "actions": [
            {
              "name": "save_response",
              "params": {
                "tag": "screen_related_workflows_expected_count",
                "attr": "answer",
                "value": {
                  "type": "event",
                  "value": "search_request_count"
                }
              }
            }
          ],
          "conditions": {
            "all": [
              {
                "left": {
                  "type": "event",
                  "value": "source_action"
                },
                "operator": "eq",
                "right": {
                  "type": "value",
                  "value": "screen_related_workflows"
                }
              }
            ]
          }
        }
      ]
    }
  ]
}
```

## Examples

## Checking If Screening Completed when both screening actions are used

```json
{
  "kind": {...},
  "name": "test_screening_completion",
  "stepgroups": {
    "0": {
      "tag": "test_sg",
      "name": "Test SG",
      "steps": {
        "0": {
          "tag": "test_step",
          "name": "Test Step",
          "fields": {
            "0": {
              "tag": "screen_entity_expected_count",
              "body": "Screen Entity Count",
              "size": 3,
              "field_type": "integer",
              "default_value": -1
            },
            "1": {
              "tag": "screen_related_workflows_expected_count",
              "body": "Screen Related WFs Count",
              "size": 3,
              "field_type": "integer",
              "default_value": -1
            },
            "2": {
              "tag": "screening_field",
              "body": "Screening Field",
              "size": 3,
              "field_type": "screening"
            }
          },
          "step_type": "doable",
          "is_filterable": true
        }
      }
    }
  },
  "event_rules": [
    {
      "events": [
        {
          "name": "screening_initiated",
          "on_tag": "<screening_field_tag>"
        }
      ],
      "rules": [
        {
          "name": "save_screen_entity_count",
          "actions": [
            {
              "name": "save_response",
              "params": {
                "tag": "screen_entity_expected_count",
                "attr": "answer",
                "value": {
                  "type": "event",
                  "value": "search_request_count"
                }
              }
            }
          ],
          "conditions": {
            "all": [
              {
                "left": {
                  "type": "event",
                  "value": "source_action"
                },
                "operator": "eq",
                "right": {
                  "type": "value",
                  "value": "screen_entity"
                }
              }
            ]
          }
        },
        {
          "name": "save_screen_related_workflows_count",
          "actions": [
            {
              "name": "save_response",
              "params": {
                "tag": "screen_related_workflows_expected_count",
                "attr": "answer",
                "value": {
                  "type": "event",
                  "value": "search_request_count"
                }
              }
            }
          ],
          "conditions": {
            "all": [
              {
                "left": {
                  "type": "event",
                  "value": "source_action"
                },
                "operator": "eq",
                "right": {
                  "type": "value",
                  "value": "screen_related_workflows"
                }
              }
            ]
          }
        }
      ]
    },
    {
      "events": [
        {
          "name": "save_response",
          "on_tag": "<screening_field_tag>"
        }
      ],
      "rules": [
        {
          "name": "submit_step_on_screening_complete",
          "actions": [
            {
              "name": "submit_step",
              "params": {
                "tag": "test_step"
              }
            }
          ],
          "conditions": {
            "all": [
              // Check if screen_entity_expected_count is greater than -1
              {
                "left": {
                  "type": "attribute",
                  "object_type": "response",
                  "object_attribute": "answer",
                  "object_tag": "screen_entity_expected_count"
                },
                "operator": "gt",
                "right": {
                  "type": "value",
                  "value": -1
                }
              },
              // Check if screen_related_workflows_expected_count is greater than -1
              {
                "left": {
                  "type": "attribute",
                  "object_type": "response",
                  "object_attribute": "answer",
                  "object_tag": "screen_related_workflows_expected_count"
                },
                "operator": "gt",
                "right": {
                  "type": "value",
                  "value": -1
                }
              },
              // Check if the screening results field is equal to the total count of screen_entity_expected_count and screen_related_workflows_expected_count
              {
                "left": {
                  "type": "formulae",
                  "options": {
                    "default_value": 0
                  },
                  "operation": "coalesce",
                  "variables": [
                    {
                      "type": "jmespath",
                      "query": "status_counts.TOTAL",
                      "source": {
                        "type": "attribute",
                        "object_tag": "screening_results_field",
                        "object_type": "response",
                        "object_attribute": "answer"
                      }
                    }
                  ]
                },
                "operator": "eq",
                "right": {
                  "type": "formulae",
                  "operation": "sum",
                  "variables": [
                    {
                      "type": "attribute",
                      "object_type": "response",
                      "object_tag": "screen_entity_expected_count",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_type": "response",
                      "object_tag": "screen_related_workflows_expected_count",
                      "object_attribute": "answer"
                    }
                  ]
                }
              },
              // Check if the screening results field is equal to the total count of screen_entity_expected_count and screen_related_workflows_expected_count
              {
                "left": {
                  "type": "formulae",
                  "operation": "coalesce",
                  "options": {
                    "default_value": 0
                  },
                  "variables": [
                    {
                      "type": "jmespath",
                      "query": "status_counts.COMPLETED",
                      "source": {
                        "type": "attribute",
                        "object_tag": "screening_results_field",
                        "object_type": "response",
                        "object_attribute": "answer"
                      }
                    }
                  ]
                },
                "operator": "eq",
                "right": {
                  "type": "formulae",
                  "operation": "coalesce",
                  "options": {
                    "default_value": -1
                  },
                  "variables": [
                    {
                      "type": "jmespath",
                      "query": "status_counts.TOTAL",
                      "source": {
                        "type": "attribute",
                        "object_tag": "screening_results_field",
                        "object_type": "response",
                        "object_attribute": "answer"
                      }
                    }
                  ]
                }
              }
            ]
          }
        }
      ]
    }
  ]
}
```