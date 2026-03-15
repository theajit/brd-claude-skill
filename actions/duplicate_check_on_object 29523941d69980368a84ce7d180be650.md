# duplicate_check_on_object

Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: sync

# Description

To search for duplicates/existing objects when creating/linking a WF to an object 

- Why
    
    In OS3, the platform distinguishes between two main entities: Workflows and Records (SDOs). While the logical and active components have shifted to SDOs, current search and duplicate check operations are still performed on the Workflow entity. This can result in misleading information—for example, a workflow may display as "Approved" even if the supplier has since been off-boarded or their status has changed. Such inconsistencies can confuse users and hinder their ability to make informed decisions, as the actual, up-to-date status of a supplier may not be visible.
    

## Allowed on events

## Params

[Parameters](Parameters%2029523941d699802ba7d7d734dee99747.csv)

## Associated error codes

[ECA_VAL_1230](https://www.notion.so/ECA_VAL_1230-13d23941d69981548107d91de2b46b0f?pvs=21) 

## Caveats

# Examples

```json

{
    "tag": "integration_field_tag",
    "object_tag": "engagement_object_type",
    "logic": {
        "operator": "AND",
        "conditions": [{"field": "object_name", "match_type": "icontains", "required": True}],
    },
    "values": {"object_name": {"type": "value", "value": "Child"}},
    "object_status": ["object_status_active_tag"],
    "hierarchy": {"type": "data_object_reference", "value": "root", "relation_path": "children"},
		"search_through_es": false
}

```

- Example when Elastic Search is used
    
    P.S.: ElasticSearch supports only exact and match operations/match_type only
    
    <aside>
    💡
    
    ngrm/trgm is not added in ElasticSearch as of now
    
    </aside>
    
    ```json
    
    {
        "tag": "integration_field_tag",
        "object_tag": "engagement_object_type",
        "logic": {
            "operator": "AND",
            "conditions": [{"field": "object_name", "match_type": "match", "required": True}],
        },
        "values": {"object_name": {"type": "value", "value": "Child"}},
        "object_status": ["object_status_active_tag"],
        "hierarchy": {"type": "data_object_reference", "value": "root", "relation_path": "children"},
    		"search_through_es": true
    }
    
    ```
    

# Use Case

Action is used to search the objects under WF over two categories

### Global object filtering across the client

Here search is done over the provided object_type

- example (search is done on all entity objects)
    
    ```python
    
    {
        "tag": "integration_field_tag",
        "object_tag": "entity_object_type",
        "logic": {
            "operator": "AND",
            "conditions": [{"field": "object_name", "match_type": "icontains", "required": True}],
        },
        "values": {"object_name": {"type": "value", "value": "Child"}},
        "object_status": ["object_status_active_tag"],
       
    }
    
    ```
    

### Hierarchical object filtering within a supplier context

Respective/linked objects are fetched, which relate to WF and search is done over those

- Example 1
    
    Here referenced object is fetched, and a search is done on that object only
    
    ```json
    
    {
        "tag": "integration_field_tag",
        "object_tag": "engagement_object_type",
        "logic": {
            "operator": "AND",
            "conditions": [{"field": "object_name", "match_type": "icontains", "required": True}],
        },
        "values": {"object_name": {"type": "value", "value": "Child"}},
        "object_status": ["object_status_active_tag"],
        "hierarchy": {"type": "data_object_reference", "value": "root"},
    }
    
    ```
    
- Example 2
    
    Here first reference object is fetched (engagement), then all the entities are fetched, and a search is done over that
    
    <aside>
    💡
    
    object_tag should contain the valid object type tag over which the search will be executed
    
    </aside>
    
    ```json
    
    {
        "tag": "integration_field_tag",
        "object_tag": "entity_object_type",
        "logic": {
            "operator": "AND",
            "conditions": [{"field": "object_name", "match_type": "icontains", "required": True}],
        },
        "values": {"object_name": {"type": "value", "value": "Child"}},
        "object_status": ["object_status_active_tag"],
        "hierarchy": {"type": "data_object_reference", "value": "engagement", "relation_path": "entity"},
    }
    
    ```
    

# Reference

For the Filters and values structure

[Defining duplicate check config](https://www.notion.so/Defining-duplicate-check-config-22d23941d6998044aa34d22e662fee76?pvs=21)

- Configuring Custom Column In Duplicate Check Records Table
    
    To display custom columns in the duplicate objects table:
    
    - In that field's definition, set extra.columns to an array of field tags (e.g., ["name", "status", "custom_field_tag"]).
    
    ```matlab
    "extra": {
    	"columns": ["field_tag_1"]
    }
    ```