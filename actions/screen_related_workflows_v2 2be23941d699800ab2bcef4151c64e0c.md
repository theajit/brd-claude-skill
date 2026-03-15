# screen_related_workflows_v2

Allowed on events: all
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: async

# Description

<aside>
🚨

Although action is executed in synchronous manner, screening requests are created in asynchronous manner. It might take some time for requests to reflect on `screening` field.

</aside>

This action schedules multiple entities for screening using data from related workflows. It supports input from multiple child kinds and deduplication across both the child data provided and the existing screening data for the Workflow. This action will create a search requests for various entities, which then will be processed by `hermes` and monitored.

## Allowed on events

- Allowed on all events

## Params

[Parameters](Parameters%202be23941d699812a8748e5ffa901560e.csv)

## Associated error codes

[ECA_VAL_0083](https://www.notion.so/ECA_VAL_0083-13d23941d699815f99f0f0acedddf34a?pvs=21)

[ECA_VAL_1000](https://www.notion.so/ECA_VAL_1000-13d23941d699818cab12f00ef636add1?pvs=21)

[ECA_VAL_1217](https://www.notion.so/ECA_VAL_1217-13d23941d699811baf1cdd330efeeed1?pvs=21)

[ECA_VAL_1253](https://www.notion.so/ECA_VAL_1253-18123941d69980dbb430fc0c1d97eed1?pvs=21)

[ECA_VAL_1257](https://www.notion.so/ECA_VAL_1257-20223941d699803bb475c5868fc350e4?pvs=21)

## Caveats

- Hermes client configuration is required for this action to run.
- Does not handle duplication for workflows created from objects with screening at this time. (This is planned in the future)
- Only supports deduplication based on required fields, will error out if `request_data_mapping` does not contain one of the required fields
    - Also considers Null/Blank in `required` fields of `dedupe_config` as distinct from scenario where the same field is not Null/Blank
- Deduplication happens in same order of child kinds provided in `related_workflow_mappings`
    - So if your `related_workflow_mappings` contains:
        
        ```json
        [
            {
                "child_kind": "shareholder",
                "root_object_reference": "ubo_shareholder",
                "relation_path": [
                    "ubos",
                    "shareholders"
                ],
                ...
            },
            {
                "child_kind": "director",
                "root_object_reference": "ubo_director",
                "relation_path": [
                    "ubos",
                    "directors"
                ],
                ...
            }
        ]
        ```
        
    - And you have related workflows:
        - Shareholder 1
        - Shareholder 2
        - Director 1 (Duplicate of Shareholder 1)
        - Director 2
    - No matter if the `request_data_mapping` contains more fields for the `director` kind that are not in the mapping for the `shareholder` kind. Screening for Shareholder 1 will be executed, and screening for Director 1 will be skipped. If you want it to work in the other direction, you would need to add the `director` child kind first in the list.

# Examples

<aside>
💡

Structure of `request_data_mapping` and `related_workflow_mappings` might vary depending upon provider and child workflow configuration, this is just a sample implementation.

</aside>

<aside>
📌

Structure of `request_metadata_mapping` in `related_workflow_mappings` might vary depending upon provider and child workflow configuration, this is just a sample implementation. This is mostly used onnly for keeping some metadata information along with search request and thia data is not passed to the hermes pipeline.

Currently we are using this to identify SAYARI_GRAY_LIST integration with hermes with example value: 

"request_metadata_mapping": {
                        "api_sub_classification": {"type": "static", "value": "SAYARI_GRAY_LIST"}, // static value used for all child workflows of this kind
                    },

</aside>

- **Example Config**
    
    ```json
    {
            "name": "screen_related_workflows",
            "params": {
                "screening_field_tag": "screening_field",
                "provider": "DOW_JONES",
                "related_workflow_mappings": [
                    {
                        "root_object_reference": "ubo_shareholder", // object linked with workflow
                        "relation_path": ["ubos", "shareholders"], // path to get the related objects from root object and fetch the linked workflows
                        "child_kind": "ubo_shareholder", // tag of child workflow kind
                        "should_screen_field": "should_screen", // tag of boolean field
                        "search_request_id_field": "search_request_id", // tag of field to store request_id after screening
                        "search_request_name_field": "entity_name", // tag of field that contains full entity name to be displayed for screening request
                        "request_data_mapping": {
                            "country": {"type": "field_tag", "value": "country"}, // request_data from field in child_workflow
                            "entity_type": {"type": "field_tag", "value": "entity_type"},
                            ...
                        }
                    },
                    {
                        "root_object_reference": "ubo_director", // object linked with workflow
                        "relation_path": ["ubos", "directors"], // path to get the related objects from root object and fetch the linked workflows
                        "child_kind": "ubo_director",
                        "should_screen_field": "send_for_screening",
                        "search_request_id_field": "request_id",
                        "search_request_name_field": "director_full_name",
                        "request_data_mapping": {
                            "country": {"type": "field_tag", "value": "country_code"},
                            "entity_type": {"type": "static", "value": "PERSON"}, // static value used for all child workflows of this kind
                            ...
                        }, //required in most cases
                        "request_metadata_mapping": {
                            "api_key": {"type": "field_tag", "value": "field_tag1"},
                            "api_sub_classification": {"type": "static", "value": "SAYARI_GRAY_LIST"}, // static value used for all child workflows of this kind
                            ...
                        }, // optional only required for SAYARI GRAY LIST
    
                    },
                    ...
                ],
                "dedupe_config": {
                    "required": [
                        "name",
                        "country",
                    ],
                    "dedupe_against_parent_object": true,
                    "parent_object_reference": "supplier"
                }
            }
        }
    ```