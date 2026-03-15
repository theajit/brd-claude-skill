# related_workflow_mappings

Description: JSON Object to determine how to construct screening request_data from child workflow fields
Mandatory?: Yes
Type: object

Contains a set of required values:

- `child_kind`
    - Kind tag of the Child Workflow Kind that contains the data sent for screening
- `should_screen_field`
    - Field Tag of a boolean field in the child workflow
    - If True or Empty, then this child workflow’s data will be sent for screening
    - If False, then this child workflow’s data will not be sent for screening
        - Useful if, for example you only want to send child workflow for screening if shareholding % > 15%
- `search_request_id_field`
    - Text field to store `request_id` of the screening request created from this child workflow
    - This data will then be passed on to the UBO Object created for this workflow
    - In the case of duplicates, all duplicates will receive the same request_id value in this field
- `search_request_name_field`
    - Text field with the full name of the person/company sent for screening
    - This will be what is rendered as the Label for the screening request in the parent workflow’s screening field
- `request_data_mapping`
    - JSON Object with mapping of `key`: to `field_tag` or `static_value` sent for screening
    - Left side will be key sent to Hermes Pipeline as input for screening
    - Right side will be either:
        - Static Value - in this case the string value will be sent in assembled request data
        - Field Tag - in this case, the value sent will be pulled from a field in the child workflow
        - System Variable - in this case, the value sent will be pulled from SYS_VAR in constance config
        - Environment Variable - in this case, the value sent will be pulled from ENV_VARS in constance config
    - Example
        - Sample JSON
            
            ```json
            {
            	"country": {"type": "field_tag", "value": "country_code"},
            	"tax_identifier": {"type": "field_tag", "value": "tax_id"},
            	"entity_type": {"type": "static", "value": "PERSON"},
            	"case_id": {"type": "sys_var", "value": "case_id"},
            	"some_id": {"type": "env_var", "value": "some_id"}
            }
            ```
            
        - How `request_data` would be constructed for the Sample JSON
            - Given you had that sample JSON in your `request_data_mapping` , and there were two child workflows created during vendor onboarding.
            - WF 1
                - `country_code` field with value “USA”
                - `tax_identifier` field with value “1234”
            - WF 2
                - `country_code` field with value “RUS”
                - `tax_identifier` field with value “4567”
            - The `request_data_mapping` will generate the following `request_data` list for screening
                
                ```json
                [	
                	{
                		"country": "USA",
                		"tax_identifier": "1234"
                		"entity_type": "PERSON"
                	},
                	{
                		"country": "RUS",
                		"tax_identifier": "4567"
                		"entity_type": "PERSON"
                	}
                ]
                ```