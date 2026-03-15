# bulk_link_child_workflows

Allowed on events: all
Available in Studio: Yes
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: sync

<aside>
🚨

This action is slow in performance, use it wisely.

</aside>

# Description

This action is used to link workflows from sibling hierarchy as current workflows children.

In Google SCRM scenario, this is relevant to link all product workflows from supplier workflow to site workflow.

### Syntax

```json
// This action will identify all child product workflows linked to supplier workflow and then will link those as child workflows to current (site) workflow.
{
    "name": "bulk_link_child_workflows",
    "params": {
        "common_parent": {
            "kind": "supplier",
            "level": 1
        },
        "kind_tag": "product",
        "relation_type": "parent"
    }
}
```

### Caveat

- There is no validation for kind tags during config deployment to ensure that there is no dependency order established between kinds. Existence of kind tags is checked whenever action is executed, if not found then an error is logged onto CX sentry.

## Allowed on events

This action is allowed on all events.

## Params

[Parameters](Parameters%2026123941d6998027a7c2cd9b9fbaa968.csv)

## Associated error codes

## Caveats

# Examples

- SCRM (Link existing product workflows to site workflow which have supplier workflow as common parent workflow)
    
    <aside>
    🚨
    
    This action is executed from site workflow.
    
    </aside>
    
    ```json
    {
        "name": "bulk_link_child_workflows",
        "params": {
            "common_parent": {
                "kind": "supplier",
                "level": 1
            },
            "kind_tag": "product",
            "relation_type": "parent"
        }
    }
    ```
    
- SCRM (Link new product workflow to existing site workflows which have supplier workflow as common parent workflow)
    
    <aside>
    🚨
    
    This action is executed from product workflow.
    
    </aside>
    
    ```json
    {
        "name": "bulk_link_child_workflows",
        "params": {
            "common_parent": {
                "kind": "supplier",
                "level": 1
            },
            "kind_tag": "site",
            "relation_type": "child"
        }
    }
    ```