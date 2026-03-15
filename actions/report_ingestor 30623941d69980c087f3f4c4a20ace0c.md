# report_ingestor

Allowed on events: submit_step
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: async

# Description

- Action to generate XBRL report on step submit includes two steps
    - Define action in rules
    - Define context in the admin panel
    - To include workflow context you need to define `ContextTemplate` in Admin panel (`admin/file_rendering/contexttemplate/`).
        - Example: [https://ecatest.slackcart.com/admin/file_rendering/contexttemplate/1/change/](https://ecatest.slackcart.com/admin/file_rendering/contexttemplate/1/change/)
        - Valid attributes sample: [https://www.notion.so/certa/Cypher-template-1a123941d69980af829edf546d06168e?pvs=4#1a323941d69980fda723d384566d13dd](https://www.notion.so/Cypher-template-Backend-resolution-1a123941d69980af829edf546d06168e?pvs=21)

## Allowed on events

- `submit_step`

## Params

[Parameters](Parameters%2030623941d6998192b00ff70d689d3da8.csv)

## Associated error codes

`invalid_context_attribute` : Will be raised if attribute reference via `context_template_slug` is not valid for the given kind.

## Caveats

- Access check is not supported right now

# Examples

```python
 "actions": [{
        "name": "report_ingestor",
        "params": {
            "target_field_tag": "field_tag_1",  # field tag where generated PDF should be stored
            "version_field_tag": "field_tag_2",  # field tag where version of pdf generated per configuration
            "context_template_slug": "tag_of_template",  # Configuration where PDF attributes are defined, optional now
        }
    }]
```