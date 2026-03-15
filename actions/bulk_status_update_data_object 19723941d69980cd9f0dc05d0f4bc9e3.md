# bulk_status_update_data_object

Allowed on events: submit_step
Available in Studio: Yes
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: sync

# Description

This action:

- If an object and ObjectStatus exist it will fetch the related object and update that status

## Allowed on events

- `submit_step`

## Params

[Parameters](Parameters%2019723941d69980e98745c028507a702e.csv)

## Important Information about parameters

This action supports bulk updating statuses in the following scenarios

1. Update ALL related objects 
    1. To do this, you must provide `data_object_reference` and `rel_paths_status_map` 
2. Update SELECTED related objects
    1. This is best used with the new `data_objects_table` [field](https://www.notion.so/JSON-Validations-0bc4388ec0f24010ba51572c70793e7a?pvs=21) 
    2. You can use an ECA fact in the action to pass on the response of the field
    3. To use this, you must provide the `object_ids` FACT and `status` 
3. **These strategies are mutually exclusive in nature**

## Associated error codes

- `ECA_VAL_1230`

## **Caveat**

The action will fail if:

- The data object type doesn't exist
- Object Status Doesn’t exist
- Invalid mapping provided in `rel_paths_status_map`
- Object Update fails

# Examples

- Object Types
    - entity
        
        ```json
        {
          "properties": {
            "dba_name": {
              "type": "string"
            },
            "full_address": {
              "type": "string"
            },
            "company_website": {
              "type": "url"
            },
            "legal_business_name": {
              "type": "string"
            }
          }
        }
        ```
        
    - kyc
        
        ```json
        {
          "properties": {
            "entity": {
              "type": "foreign_key",
              "x-relationship": {
                "to_object_type": "entity",
                "relationship_type": "ForeignKey",
                "reverse_relation_name": "kycs"
              }
            },
            "dba_obj": {
              "type": "string"
            },
            "region_obj": {
              "type": "string"
            },
            "website_obj": {
              "type": "url"
            },
            "requestor_name": {
              "type": "string"
            },
            "request_for_obj": {
              "type": "string"
            },
            "requestor_email": {
              "type": "email"
            },
            "email_address_obj": {
              "type": "email"
            },
            "last_approved_date": {
              "type": "date"
            },
            "counterparty_i_o_obj": {
              "type": "string"
            },
            "counterparty_name_obj": {
              "type": "string"
            },
            "counterparty_type_obj": {
              "type": "string"
            },
            "legal_entity_name_obj": {
              "type": "string"
            },
            "vendor_risk_rating_obj": {
              "type": "string"
            },
            "contract_expiration_date": {
              "type": "date"
            },
            "counterparty_country_obj": {
              "type": "string"
            },
            "combined_comp_cham_emails": {
              "type": "array",
              "items": {
                "type": "string"
              }
            }
          }
        }
        ```
        
    - director
        
        ```json
        {
          "properties": {
            "kyc": {
              "type": "foreign_key",
              "x-relationship": {
                "to_object_type": "kyc",
                "relationship_type": "ForeignKey",
                "reverse_relation_name": "directors"
              }
            },
            "gender": {
              "type": "string"
            },
            "country": {
              "type": "string"
            },
            "dob_obj": {
              "type": "date"
            },
            "nationality": {
              "type": "string"
            },
            "director_name": {
              "type": "string"
            }
          }
        }
        ```
        
- Update entity from kyc
    
    ```json
    {
        "name": "bulk_status_update_data_object",
        "params": {
    		    // a reference which point to kyc
            "data_object_reference": "kyc-reference-tag",
            "rel_paths_status_map": {
                // a forward chain relation (direct attribute name)
                "entity": "status_to_update"
            }
        }
    }
    ```
    
- Update director from kyc
    
    ```json
    {
        "name": "delete",
        "params": {
    		    // a reference which point to kyc
            "data_object_reference": "kyc-reference-tag",
            "rel_paths_status_map": {
                // to update director object status which are related to kyc
                // kyc don't have director as direct field
                // instead director have kyc field with reverse relation directors
                // add the reverse relation key here
                "directors": "status_to_update",
            }
        }
    }
    ```
    
- Update kyc from the director
    
    ```json
    {
        "name": "bulk_status_update_data_object",
        "params": {
    		    // a reference which point to director
            "data_object_reference": "director-reference-tag",
            "rel_paths_status_map": {
                // to update director object status which are related to kyc
                // a forward chain (direct attribute name)
                "kyc": "status_to_update",
            }
        }
    }
    ```
    
- To update chained objects
    
    Suppose We have another Type: `address` which is a direct attribute to the director
    
    - Update address from kyc
        
        ```json
         {
            "name": "bulk_status_update_data_object",
            "params": {
        		    // a reference which point to kyc
                "data_object_reference": "kyc-reference-tag",
                // from kyc got to directors (reverse relation) then go to address direct relation to director
                "rel_paths_status_map": {
                    "directors.address": "status_to_update",
                }
            }
        }
        ```
        
    - Update address from the director
        
        ```json
        {
            "name": "bulk_status_update_data_object",
            "params": {
        		    // a reference which point to director
                "data_object_reference": "director-reference-tag",
                "rel_paths_status_map": {
                    // 
                    // a forward chain from director to address (direct attribute name)
                    "address": "status_to_update",
                }
            }
        }
        ```
        
- To Update selected data objects from the `data_objects_table` field
    
    ```python
    {
        "name": "bulk_status_update_data_object",
        "params": {
            "object_ids": {
                "type": "attribute",
                "object_type": "response",
                "object_attribute": "answer",
                "object_tag": "<field_tag_of_the_data_objects_table_field>",
            },
            "status": "high",
        },
    }
    ```
    
- Config Example
    
    ```json
    {
        "kind": {
            "tag": "test_kind",
            "name": "Test Kind",
            "default_status": "in_progress",
            "permissions": {
                "static_groups": {
                    "Admin": [
                        "add_workflow"
                    ]
                },
                "dynamic_groups": {}
            }
        },
        "name": "Test WF",
        "stepgroups": {
            "0": {
                "tag": "step_group_1",
                "name": "Step Group 1",
                "steps": {
                    "0": {
                        "tag": "step_1",
                        "name": "Step 1",
                        "fields": {
                            "1": {
                                "tag": "employer",
                                "body": "Employer",
                                "field_type": "integer"
                            }
                        }
                    }
                }
            }
        },
        "event_rules": [
            {
                "events": [
                    {
                        "name": "submit_step",
                        "on_tag": "step_1",
                        "on_type": "step"
                    }
                ],
                "rules": [
                    {
                        "name": "random_name",
                        "conditions": {},
                        "actions": [
                            {
                                "name": "bulk_status_update_data_object",
                                "params": {
                                    "data_object_reference": "kyc",
                                    "rel_paths_status_map": {
                                        "director.address": "high"
                                    }
                                }
                            }
                        ]
                    }
                ]
            }
        ]
    }
    
    ```
    

# Related Doc

[Object/Record Status ](https://www.notion.so/Object-Record-Status-18423941d69980058f31c58fa10e8e84?pvs=21) 

[Data Object Reference](https://www.notion.so/Data-Object-Reference-14f23941d699801aab4bd51ff04729bf?pvs=21)