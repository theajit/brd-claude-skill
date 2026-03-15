# create_child_workflow_v2

Allowed on events: all
Available in Studio: Yes
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: create_child_workflows
Sync or Async: async

# Description

This action is used to create child workflows in bulk. While creating child workflows, this action ensures that duplicate workflows are not created for following scenarios:

- If child workflow data sent to action has duplicate child workflow data
- If duplicate check is configured as action parameter

### Syntax

```json
{
    "name": "create_child_workflow_v2",
    "params": {
       "kind": "<kind_tag>",
       "name": {
           "type": "one|many",
           "fact": {<fact expression>}
       },
       "field_values": {
           "<child workflow field tag>": {
               "type": "one|many",
               "fact": {<fact expression>}
           }, ...
       },
       "duplicate_check": {
           "check_across": "root|parent|parent_and_parent_siblings",
           "fuzzy_threshold": {
               "<child workflow field tag>": <decimal value between 0 and 1>,
               ...
           },
           "update_duplicate_workflow": <true|false>,
           "update_duplicate_workflow_answers": <true|false>,
           "filter_logic": {
               "operator": "AND|OR",
               "conditions": [
                   {
                       "field": "<child workflow field tag>",
                       "match_type": "eq"
                   }, ...
               ]
           }
       }
    }
}
```

### NOTE

1. In this action, we have introduced a new expression type: `OneOrManyFactExpression`
2. If type of this expression is `one`, then fact output should be used as single value.
3. If type of this expression is `many`, then fact output should be used as list of values.

## Allowed on events

This action is allowed on all events.

[Parameters](Parameters%2023923941d6998084839affa24a9d8111.csv)

## Associated error codes

[ECA_VAL_1229](https://www.notion.so/ECA_VAL_1229-13d23941d69981228db9c1f787cc69a7?pvs=21)

[ECA_VAL_1264](https://www.notion.so/ECA_VAL_1264-23923941d69980648b6be85134f1b489?pvs=21)

## Caveats

- If action input returns duplicate data for workflow creation, then only one row is considered for workflow creation.
- There is no validation on `kind` and child workflow kind’s `field_tag` defined in action parameters because this will create a dependency order between kinds which is not maintainable in longer run.
    - To deal with validity of kind / child workflow kind field tags, a runtime error will be raised by action if relevant details does not exist at the time of execution of action.
- User triggering bulk child workflow creation should have write access to parent workflow from which child workflows are to be created, if for any reason user triggering this rule chain does not have write access to parent workflow then duplicate check will be skipped.
- If `name` is of `many` fact type and there are fields with `many` fact type, then output of both facts should return same number of values, otherwise an error will be raised when creating child workflow and workflow creation will be skipped.
- If `name` is of `one` fact type and there are fields with `many` fact type, then output of field fact is expected to contain only one value. If not, then an error will be raised when creating child workflow and workflow creation will be skipped.

# Associated Event

This action generates `create_child_workflows` event when all the child workflows are created. NOTE: This is an async event generated not in rule chain, but by the executing task.

[create_child_workflows](https://www.notion.so/create_child_workflows-2ab23941d69980bfaf3cf9ecfdeef2e3?pvs=21)

# Examples