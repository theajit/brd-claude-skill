# Best Practices for writing a Clean Code in OS3

<aside>
💡

ECA is explicit in nature not implicit, it will execute what and how you have the written logic without assuming anything. If logic does not exist, it will not update anything

</aside>

## 🛑 Mandatory Code Standards

- **Tags**: Max 50 chars, lowercase with underscores only, no special characters
- Assign Responsible groups to all swimlanes
- **Process Flow**: Add Events and Rules in logical order matching workflow sequence
    - Example: Rules to trigger on event of first step initiation, first step submission, then second and so on
    
    ```json
    {
          "rules": [
            {
              "name": "disable_fields_name_country",
              "actions": [
                {
                  "name": "update_field",
                  "order": 1,
                  "params": {
                    "tag": "legal_business_name_b665e285",
                    "is_read_only": {
                      "type": "condition",
                      "clauses": [
                        {
                          "condition": {
                            "all": [
                              {
                                "left": {
                                  "type": "value",
                                  "value": [
                                    "api_user@getcerta.com",
                                    "certa_bot@certa.in"
                                  ]
                                },
                                "right": {
                                  "type": "settings",
                                  "settings_type": "workflow_creator_email"
                                },
                                "operator": "contains"
                              }
                            ]
                          }
                        }
                      ]
                    }
                  }
                },
                {
                  "name": "update_field",
                  "order": 2,
                  "params": {
                    "tag": "country_3_code",
                    "is_read_only": {
                      "type": "condition",
                      "clauses": [
                        {
                          "condition": {
                            "all": [
                              {
                                "left": {
                                  "type": "value",
                                  "value": [
                                    "api_user@getcerta.com",
                                    "certa_bot@certa.in"
                                  ]
                                },
                                "right": {
                                  "type": "settings",
                                  "settings_type": "workflow_creator_email"
                                },
                                "operator": "contains"
                              }
                            ]
                          }
                        }
                      ]
                    }
                  }
                },
                {
                  "name": "update_field",
                  "order": 3,
                  "params": {
                    "tag": "entity_google_address",
                    "is_enabled": {
                      "type": "condition",
                      "clauses": [
                        {
                          "condition": {
                            "all": [
                              {
                                "left": {
                                  "type": "value",
                                  "value": [
                                    "api_user@getcerta.com",
                                    "certa_bot@certa.in"
                                  ]
                                },
                                "right": {
                                  "type": "settings",
                                  "settings_type": "workflow_creator_email"
                                },
                                "operator": "contains"
                              }
                            ]
                          }
                        }
                      ]
                    }
                  }
                }
              ]
            }
          ],
          "events": [
            {
              "name": "initiate_step",
              "on_tag": "company_profile_0862388d"
            }
          ]
        },
        {
          "rules": [
            {
              "name": "assing_step_to_google_manager_create_supp_object",
              "actions": [
                {
                  "name": "assign_step",
                  "order": 1,
                  "params": {
                    "tag": "entity_matches",
                    "users": [
                      {
                        "type": "attribute",
                        "object_tag": "internal_google_manager_email",
                        "object_type": "response",
                        "object_attribute": "answer"
                      }
                    ],
                    "user_tag": "Assignee"
                  }
                },
                {
                  "name": "assign_step",
                  "order": 2,
                  "params": {
                    "tag": "validate_products",
                    "users": [
                      {
                        "type": "attribute",
                        "object_tag": "internal_google_manager_email",
                        "object_type": "response",
                        "object_attribute": "answer"
                      }
                    ],
                    "user_tag": "Assignee"
                  }
                },
                {
                  "name": "assign_step",
                  "order": 3,
                  "params": {
                    "tag": "review_sites",
                    "users": [
                      {
                        "type": "attribute",
                        "object_tag": "internal_google_manager_email",
                        "object_type": "response",
                        "object_attribute": "answer"
                      }
                    ],
                    "user_tag": "Assignee"
                  }
                },
                {
                  "name": "assign_step",
                  "order": 4,
                  "params": {
                    "tag": "initiate_supplier_survey",
                    "users": [
                      {
                        "type": "attribute",
                        "object_tag": "internal_google_manager_email",
                        "object_type": "response",
                        "object_attribute": "answer"
                      }
                    ],
                    "user_tag": "Assignee"
                  }
                },
                {
                  "name": "screen_entity",
                  "order": 6,
                  "params": {
                    "tag": "screening_results_field",
                    "name": {
                      "type": "attribute",
                      "object_tag": "legal_business_name_b665e285",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    "provider": "SAYARI_PEID",
                    "request_data": {
                      "name": {
                        "type": "attribute",
                        "object_tag": "legal_business_name_b665e285",
                        "object_type": "response",
                        "object_attribute": "answer"
                      },
                      "type": {
                        "type": "attribute",
                        "object_tag": "vendor_type4964",
                        "object_type": "response",
                        "object_attribute": "answer"
                      },
                      "wf_uid": {
                        "type": "attribute",
                        "object_type": "workflow",
                        "object_attribute": "uid"
                      },
                      "address": {
                        "type": "attribute",
                        "object_tag": "entity_google_address",
                        "object_type": "response",
                        "object_attribute": "answer"
                      },
                      "country": {
                        "type": "attribute",
                        "object_tag": "country_3_code_inh",
                        "object_type": "response",
                        "object_attribute": "answer"
                      },
                      "profile": {
                        "type": "value",
                        "value": "suppliers"
                      },
                      "hs_codes": {
                        "type": "attribute",
                        "object_tag": "hs_codes_for_peid_input",
                        "object_type": "response",
                        "object_attribute": "answer"
                      },
                      "custom_wf_url": {
                        "type": "settings",
                        "settings_type": "workflow_url"
                      },
                      "sayari_project_id": {
                        "type": "settings",
                        "settings_name": "project_id",
                        "settings_type": "env_var"
                      }
                    },
                    "skip_index_distribution_keys": [
                      "address",
                      "country"
                    ]
                  },
                  "dedupe_config": {
                    "required": [
                      "name",
                      "country",
                      "address",
                      "type",
                      "profile"
                    ],
                    "parent_object_reference": "supplier",
                    "dedupe_against_parent_object": true
                  }
                },
                {
                  "name": "save_response",
                  "order": 7,
                  "params": {
                    "tag": "supplier_contacts_name_inh",
                    "attr": "answer",
                    "value": {
                      "type": "attribute",
                      "object_tag": "supplier_contacts_name",
                      "object_type": "response",
                      "object_attribute": "answer"
                    }
                  }
                },
                {
                  "name": "save_response",
                  "order": 8,
                  "params": {
                    "tag": "supplier_contacts_email_inh",
                    "attr": "answer",
                    "value": {
                      "type": "attribute",
                      "object_tag": "supplier_contacts_email",
                      "object_type": "response",
                      "object_attribute": "answer"
                    }
                  }
                },
                {
                  "name": "sync_data_object",
                  "order": 9,
                  "params": {
                    "data_mapping": [
                      {
                        "workflow_attribute": {
                          "type": "attribute",
                          "object_tag": "legal_business_name_b665e285",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        "data_object_attribute": "legal_name"
                      },
                      {
                        "workflow_attribute": {
                          "type": "attribute",
                          "object_tag": "supplier_id",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        "data_object_attribute": "internal_supplier_id"
                      },
                      {
                        "workflow_attribute": {
                          "type": "attribute",
                          "object_tag": "supplier_contacts_name_inh",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        "data_object_attribute": "supplier_contact"
                      },
                      {
                        "workflow_attribute": {
                          "type": "attribute",
                          "object_tag": "supplier_contacts_email_inh",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        "data_object_attribute": "contact_email"
                      },
                      {
                        "workflow_attribute": {
                          "type": "attribute",
                          "object_tag": "country_3_code_labels",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        "data_object_attribute": "site_countries_obj"
                      }
                    ],
                    "data_object_name": {
                      "type": "attribute",
                      "object_tag": "legal_business_name_b665e285",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    "data_object_type": "supplier",
                    "data_object_status": "survey_in_progress",
                    "data_object_reference": "supplier"
                  }
                }
              ]
            },
            {
              "name": "enable_google_user_swimlane_stesp",
              "actions": [
                {
                  "name": "enable_step",
                  "order": 1,
                  "params": {
                    "tag": "entity_matches"
                  }
                },
                {
                  "name": "enable_step",
                  "order": 2,
                  "params": {
                    "tag": "validate_products"
                  }
                },
                {
                  "name": "enable_step",
                  "order": 3,
                  "params": {
                    "tag": "review_sites"
                  }
                },
                {
                  "name": "enable_step",
                  "order": 4,
                  "params": {
                    "tag": "initiate_supplier_survey"
                  }
                }
              ]
            },
            {
              "name": "hs_codes_name_save_response",
              "actions": [
                {
                  "name": "save_response",
                  "order": 2,
                  "params": {
                    "tag": "hs_codes_names",
                    "attr": "answer",
                    "value": {
                      "type": "jinja",
                      "value": "{%- set all_hs_codes = root.fields.hs_codes.response.answer -%}{%- set hs_code_list = all_hs_codes.split('~') -%}{%- set hs_codes_name_list = [] -%}{%- for hs_code in hs_code_list -%}{%- set _ = hs_codes_name_list.append(extra_json.country_data_mapping.hs_code_name_map[hs_code].name) -%}{%- endfor -%}{{- hs_codes_name_list|default('')|join('~') -}}",
                      "extra_json_tags": [
                        "country_data_mapping"
                      ]
                    }
                  }
                }
              ],
              "conditions": {
                "all": [
                  {
                    "left": {
                      "type": "attribute",
                      "object_tag": "hs_codes",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    "right": {
                      "type": "value",
                      "value": []
                    },
                    "operator": "is_not"
                  }
                ]
              }
            },
            {
              "name": "lock_company_profile_0862388d_step",
              "actions": [
                {
                  "name": "update_step_lock",
                  "order": 1,
                  "params": {
                    "tag": "company_profile_0862388d",
                    "is_locked": {
                      "type": "value",
                      "value": true
                    }
                  }
                }
              ]
            },
            {
              "name": "update_under_initial_review_status",
              "actions": [
                {
                  "name": "update_workflow_v2",
                  "order": 4,
                  "params": {
                    "status": {
                      "type": "value",
                      "value": "Under Initial Review"
                    }
                  }
                }
              ]
            }
          ],
          "events": [
            {
              "name": "submit_step",
              "on_tag": "company_profile_0862388d"
            }
          ]
        },
        {
          "rules": [
            {
              "name": "get_upstream_data_action",
              "actions": [
                {
                  "name": "schedule_integration",
                  "order": 1,
                  "params": {
                    "tag": "get_upstream_data",
                    "api_key_map": {
                      "project_id": {
                        "type": "settings",
                        "settings_name": "project_id",
                        "settings_type": "env_var"
                      },
                      "product_filter": {
                        "type": "attribute",
                        "object_tag": "hs_codes_concat",
                        "object_type": "response",
                        "object_attribute": "answer"
                      },
                      "project_entity_id": {
                        "type": "attribute",
                        "object_tag": "peid_text",
                        "object_type": "response",
                        "object_attribute": "answer"
                      }
                    }
                  }
                },
                {
                  "name": "schedule_integration",
                  "order": 2,
                  "params": {
                    "tag": "get_upstream_data_risks",
                    "api_key_map": {
                      "project_id": {
                        "type": "settings",
                        "settings_name": "project_id",
                        "settings_type": "env_var"
                      },
                      "product_filter": {
                        "type": "attribute",
                        "object_tag": "hs_codes_concat",
                        "object_type": "response",
                        "object_attribute": "answer"
                      },
                      "project_entity_id": {
                        "type": "attribute",
                        "object_tag": "peid_text",
                        "object_type": "response",
                        "object_attribute": "answer"
                      }
                    }
                  }
                }
              ],
              "conditions": {
                "all": [
                  {
                    "left": {
                      "type": "attribute",
                      "object_tag": "peid_text",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    "right": {
                      "type": "value",
                      "value": null
                    },
                    "operator": "is_not"
                  }
                ]
              }
            },
            {
              "name": "unlock_google_user_swimlane_steps",
              "actions": [
                {
                  "name": "update_step_lock",
                  "order": 1,
                  "params": {
                    "tag": "validate_products",
                    "is_locked": {
                      "type": "value",
                      "value": false
                    }
                  }
                },
                {
                  "name": "update_step_lock",
                  "order": 2,
                  "params": {
                    "tag": "review_sites",
                    "is_locked": {
                      "type": "value",
                      "value": false
                    }
                  }
                }
              ]
            }
          ],
          "events": [
            {
              "name": "submit_step",
              "on_tag": "entity_matches"
            }
          ]
        },
        {
          "rules": [
            {
              "name": "get_products_integ_from_google_products_step",
              "actions": [
                {
                  "name": "schedule_integration",
                  "order": 1,
                  "params": {
                    "tag": "get_products",
                    "api_key_map": {
                      "peid": {
                        "type": "attribute",
                        "object_tag": "peid_text",
                        "object_type": "response",
                        "object_attribute": "answer"
                      }
                    }
                  }
                }
              ]
            },
            {
              "name": "tags_inh",
              "actions": [
                {
                  "name": "save_response",
                  "order": 1,
                  "params": {
                    "tag": "tags_final",
                    "attr": "answer",
                    "value": {
                      "type": "attribute",
                      "object_tag": "tags",
                      "object_type": "response",
                      "object_attribute": "answer"
                    }
                  }
                }
              ]
            }
          ],
          "events": [
            {
              "name": "submit_step",
              "on_tag": "validate_products"
            }
          ]
        },
        {
          "rules": [
            {
              "name": "update_survey_initiation_pending_status",
              "actions": [
                {
                  "name": "update_workflow_v2",
                  "order": 4,
                  "params": {
                    "status": {
                      "type": "value",
                      "value": "Survey Initiation Pending"
                    }
                  }
                }
              ]
            }
          ],
          "events": [
            {
              "name": "submit_step",
              "on_tag": "review_sites"
            }
          ]
        },
        {
          "rules": [
            {
              "name": "unlock_initiate_supplier_survey_step",
              "actions": [
                {
                  "name": "update_step_lock",
                  "order": 1,
                  "params": {
                    "tag": "initiate_supplier_survey",
                    "is_locked": {
                      "type": "value",
                      "value": false
                    }
                  }
                }
              ],
              "conditions": {
                "all": [
                  {
                    "left": {
                      "type": "attribute",
                      "object_tag": "validate_products",
                      "object_type": "step",
                      "object_attribute": "completed_at"
                    },
                    "right": {
                      "type": "value",
                      "value": null
                    },
                    "operator": "is_not"
                  },
                  {
                    "left": {
                      "type": "attribute",
                      "object_tag": "review_sites",
                      "object_type": "step",
                      "object_attribute": "completed_at"
                    },
                    "right": {
                      "type": "value",
                      "value": null
                    },
                    "operator": "is_not"
                  },
                  {
                    "left": {
                      "type": "attribute",
                      "object_tag": "entity_matches",
                      "object_type": "step",
                      "object_attribute": "completed_at"
                    },
                    "right": {
                      "type": "value",
                      "value": null
                    },
                    "operator": "is_not"
                  }
                ]
              }
            }
          ],
          "events": [
            {
              "name": "submit_step",
              "on_tag": "validate_products"
            },
            {
              "name": "submit_step",
              "on_tag": "review_sites"
            },
            {
              "name": "submit_step",
              "on_tag": "entity_matches"
            }
          ]
        }
    ```
    
- **Rule Naming**: Use descriptive names that clearly define purpose (e.g., `validate_customer_eligibility`)
    - Below is the snippet to enable Data Privacy Initial Review Swimlane, status change to Intake Review and send notification
    
    ```json
    {
              "name": "enable_data_privacy_initial_review_steps_status_change_intake_review_send_email",
              "actions": [
                {
                  "name": "enable_step",
                  "order": 1,
                  "params": {
                    "tag": "data_privacy_initial_review"
                  }
                },
                {
                  "name": "update_workflow_v2",
                  "order": 2,
                  "params": {
                    "status": {
                      "type": "value",
                      "value": "Intake Review"
                    }
                  }
                },
                {
                  "name": "send_notification",
                  "order": 3,
                  "params": {
                    "template": "data_privacy_initial_review",
                    "cc_emails": {
                      "type": "attribute",
                      "object_tag": "email_of_the_requestor",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    "to_emails": {
                      "type": "value",
                      "value": [
                        "SYS_VAR:IT"
                      ]
                    }
                  }
                }
              ],
              "conditions": {
                "any": [
                  {
                    "left": {
                      "type": "attribute",
                      "object_tag": "will_this_counterpart_be_requbrsApUIzbk",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    "right": {
                      "type": "value",
                      "value": true
                    },
                    "operator": "eq"
                  },
                  {
                    "left": {
                      "type": "attribute",
                      "object_tag": "is_ib_vogt_required_to_share_eq7LbF18OFs",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    "right": {
                      "type": "value",
                      "value": true
                    },
                    "operator": "eq"
                  }
                ]
              }
            }
    ```
    
- **Facts over Fields**: Use Facts instead of intermediate field storage
    
    [Use Facts instead of intermediate fields](https://www.notion.so/Use-Facts-instead-of-intermediate-fields-25c23941d69980e58272edf35a6db718?pvs=21) 
    
- **Action Ordering**: Always use `order` attribute to ensure predictable execution
    
    [Order Usage](https://www.notion.so/Order-Usage-25c23941d69980f2be36d65c325e0bf5?pvs=21) 
    
- **No Admin Steps**: Do not use - consult `@eca_cust_team`  on `#feature-eca` or `#initiative-OS3` if needed
    - No Internal step type
- **Field Control**:
    - Use Clauses for visibility/mandatory/readonly logic for fields
        - [Use Clauses for visibility/mandatory/readonly logic for fields](https://www.notion.so/Use-Clauses-for-visibility-mandatory-readonly-logic-for-fields-26223941d69980fdbce3f9bcd0efc388?pvs=21)
    - Add `is_filterable: false` for non-searchable fields in reports
- **Correct Attributes**:
    - Use `is_enabled: false` to hide the fields/step during workflow creation
        - At field Level
            
            ```json
            {
                          "tag": "no_duplicates_found",
                          "body": "<p><span style=\"font-size: 14px;\">No duplicates found</span></p>",
                          "size": 1,
                          "extra": {
                            "type": "success",
                            "show_icon": false,
                            "dismissible": false
                          },
                          "field_type": "alert",
                          "is_enabled": false
                        }
            ```
            
        - At step level
            
            ```json
            {
                      "tag": "duplicate_search",
                      "name": "Duplicate Search",
                      "fields": {
                        "0": {
                          "tag": "number_of_existing_vendors_found",
                          "body": "Number of Existing Counterparties Found",
                          "size": 3,
                          "disabled": true,
                          "field_type": "char_field",
                          "is_filterable": false
                        },
                        ...
                      },
                      "default_state": {
                        "is_enabled": false
                      },
                      "is_filterable": true
                    }
            ```
            
    - Use `is_locked:true` to lock the step when the step is enabled initially
        
        ```json
        {
                  "tag": "confirm_submit",
                  "name": "Confirm & Submit",
                  "fields": {
                    "0": {
                      "tag": "vendor_acknowledgement",
                      "body": "Counterparty Acknowledgement",
                      "extra": {
                        "section": false,
                        "isSection": true
                      },
                      "field_type": "paragraph"
                    },
                    "1": {
                      "tag": "by_submitting_an_application_individual",
                      "body": "By submitting an application to become an ibv approved counterparty, I certify  that all information submitted is true and accurate.",
                      "options": [
                        {
                          "label": "Yes",
                          "value": "Yes"
                        }
                      ],
                      "field_type": "checkbox",
                      "is_required": false,
                      "is_filterable": true
                    },
                    "2": {
                      "tag": "by_submitting_an_application_company",
                      "body": "By submitting an application to become an ibv approved counterparty, I certify that I have the authority to bind the company named in the application and certify that all information submitted is true and accurate.",
                      "options": [
                        {
                          "label": "Yes",
                          "value": "Yes"
                        }
                      ],
                      "field_type": "checkbox",
                      "is_required": false,
                      "is_filterable": true
                    },
                    "3": {
                      "tag": "thank_you_for_completing_the_rEnW1sBz6sh",
                      "body": "<p style=\"font-size: 14px;\"><span style=\"font-size: 14px;\">Thank you for completing the registration form and acknowledging the checkbox, now please proceed to submit the step. Upon submission, our reviewers will be notified accordingly. You will receive further notifications from the reviewers if any action is required.</span></p>",
                      "size": 1,
                      "extra": {
                        "type": "info",
                        "show_icon": false,
                        "dismissible": false
                      },
                      "field_type": "alert"
                    }
                  },
                  "default_state": {
                    "is_locked": true,
                    "is_enabled": false
                  }
        ```
        
- **Clean Code**: Remove empty attributes (`help_text: ""`, `extra: {}`)
- **Field Options**: Use `options: []` for select/radio/checkbox fields
- **Comments**: Use `__cs_comment` for code documentation
- **Reusable Dropdowns**: Create extra_json in Admin Panel for recurring values (Country, Year, Currency, etc.
- **Change Tracking**: Use `log_on_change` to capture field changes without submission
- Field types should be compatible for inheritance and formulae operations
    
    ```jsx
    {
      "name": "save_response",
      "params": {
        "tag": "annual_revenue",
        "attr": "answer",
        "value": {
          "type": "value",
          "value": "abc"
        }
      }
    }
    ```
    
- If field response is getting updated in a rule chain in which the condition is added on the same field then, field response action should be the last order
    
    ```json
    {
          "rules": [
            {
              "name": "enable_vendor_swimlane_steps_status_change_send_email_simplified_kyc",
              "actions": [
                {
                  "name": "enable_step",
                  "order": 1,
                  "params": {
                    "tag": "welcome_page"
                  }
                },
                {
                  "name": "enable_step",
                  "order": 2,
                  "params": {
                    "tag": "confirm_submit"
                  }
                },
                {
                  "name": "update_workflow_v2",
                  "order": 3,
                  "params": {
                    "status": {
                      "type": "value",
                      "value": "Counterparty Registration"
                    }
                  }
                },
                {
                  "name": "invite_third_party_users",
                  "order": 4,
                  "params": {
                    "emails": [
                      {
                        "type": "attribute",
                        "object_tag": "vendor_primary_contact_email_address",
                        "object_type": "response",
                        "object_attribute": "answer"
                      }
                    ],
                    "dynamic_group_names": [
                      "Counterparty"
                    ]
                  }
                },
                {
                  "name": "save_response",
                  "order": 5,
                  "params": {
                    "tag": "simplifield_or_not",
                    "attr": "answer",
                    "value": {
                      "type": "value",
                      "value": "Simplified"
                    }
                  }
                }
              ],
              "conditions": {
                "all": [
                  {
                    "left": {
                      "type": "value",
                      "value": [
                        "Banks",
                        "Land Owners"
                      ]
                    },
                    "right": {
                      "type": "attribute",
                      "object_tag": "please_specify_the_type_of_counterpart",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    "operator": "not_contains"
                  },
                  {
                    "left": {
                      "type": "attribute",
                      "object_tag": "simplifield_or_not",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    "right": {
                      "type": "value",
                      "value": ""
                    },
                    "operator": "eq"
                  },
                  {
                    "left": {
                      "type": "attribute",
                      "object_tag": "will_this_counterpart_be_requbrsApUIzbk",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    "right": {
                      "type": "value",
                      "value": false
                    },
                    "operator": "eq"
                  },
                  {
                    "left": {
                      "type": "attribute",
                      "object_tag": "is_ib_vogt_required_to_share_eq7LbF18OFs",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    "right": {
                      "type": "value",
                      "value": false
                    },
                    "operator": "eq"
                  },
                  {
                    "left": {
                      "type": "attribute",
                      "object_tag": "threshold_below_or_not",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    "right": {
                      "type": "value",
                      "value": "simplified"
                    },
                    "operator": "eq"
                  },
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
                          "query": "status_counts.SEARCH_COMPLETED",
                          "source": {
                            "type": "attribute",
                            "object_tag": "screening_results_field",
                            "object_type": "response",
                            "object_attribute": "answer"
                          }
                        }
                      ]
                    },
                    "right": {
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
                    "operator": "eq"
                  },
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
                          "query": "aggregation.\"Not Reviewed\"",
                          "source": {
                            "type": "attribute",
                            "object_tag": "screening_results_field",
                            "object_type": "response",
                            "object_attribute": "answer"
                          }
                        }
                      ]
                    },
                    "right": {
                      "type": "value",
                      "value": 0
                    },
                    "operator": "greater_than"
                  }
                ]
              }
            }
          ],
          "events": [
            {
              "name": "submit_step",
              "on_tag": "intake_form",
              "on_type": "step"
            },
            {
              "name": "save_response",
              "on_tag": "screening_results_field",
              "on_type": "field"
            }
          ]
        }
    ```
    
- Map the workflow status that denotes the end of process like Approved, Duplicate, Rejected with Completed Kind to avoid migrating the workflows and change the workflow snapshot. Lock all steps of workflows on these final statusses.
- Final status and Progress Map should be in sync
- Using SYS_VAR and ENV_VAR
    - Maintain static data like instance URL and email Distribution Lists in Constance → Config as variables
        - **Environment Variables (ENV_VAR)**:
            - A feature that supports having variable in JSON, and that variable is replaced based on what value is defined in Constance ENV_VARS after deployment. Say you have a field with `default_value`which changes for different env(alerts testing fields). Use this when the emails are likely to be changed from one environment to another. Example: For testing in lower environment, we could use internal emails, however, in [certa.site](http://certa.site) and production, the client emails must be used.
                
                We support this feature for Notification, **to_emails**, **cc_emails, bcc_emails.** You can define it as
                
                ```json
                to_emails: ["<env:ToEmails>"]
                ```
                
                In case of notification to , cc, bcc, it accepts a comma separated string of recipients , 
                
                eg. @
                
                ```json
                ENV_VARS = {"ToEmails": "subho@getcerta.com,{{supplier_email}}"}
                ```
                
                NOTE: Never use other static/dynamic recipient when using env vars
                
                ```json
                to_emails: ["<env:ToEmails>", {{test_supplier}}]
                ```
                
                The above example will ignore the environment variable and only send to **{{test_supplier}}** 
                
        - **System Variables (SYS_VAR)**:
            - A way to setup a collection of variables whose value is evaluated at runtime by the system. Right now it can be used only in `to/cc/bcc`
             in Notification defs to configure dynamic(changed from admin panel) set of emails. You can simply use a `sys var` in the process, and the actual value can be changed in real time from the constance config. This will help add/remove email IDs in the process anytime there’s a request to change it and would not require any config deployment.

## 🎯 How to Optimize your code? 🤓

### Scattered Events

In ECA, we have to define what action system need to execute and when. Add the rules based on the event instead of adding all rules on step submission. 

**Example:**  

1. Inherit Are you compliant with GDPR?(are_you_compliant_with_gdpr) field value in Data Privacy Questionnaire Step  to Are you compliant with GDPR?(are_you_compliant_with_gdpr_inherited) field in Data Privacy Review Steps
2. Set the Score in Risk Score field based on the response
3. Set the Status Indicator
4. Above 3 points has to be done for 10 fields
5. Lastly, calculate overall Risk Score in Data Privacy Review
    
    Add the rule to inherit value ,set score and status indicators based on save_response event of fields
    
    ```json
    {
          "rules": [
            {
              "name": "dpq_ques1_answer_save_in_dpr_step",
              "actions": [
                {
                  "name": "save_response",
                  "order": 1,
                  "params": {
                    "tag": "are_you_compliant_with_gdpr_inherited",
                    "attr": "answer",
                    "value": {
                      "type": "attribute",
                      "object_tag": "are_you_compliant_with_gdpr",
                      "object_type": "response",
                      "object_attribute": "answer"
                    }
                  }
                }
              ]
            },
            {
              "name": "risk_score1_value_1_save_in_dpr_step",
              "actions": [
                {
                  "name": "save_response",
                  "order": 1,
                  "params": {
                    "tag": "risk_score",
                    "attr": "answer",
                    "value": {
                      "type": "value",
                      "value": 1
                    }
                  }
                }
              ],
              "conditions": {
                "all": [
                  {
                    "left": {
                      "type": "attribute",
                      "object_tag": "are_you_compliant_with_gdpr",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    "right": {
                      "type": "value",
                      "value": true
                    },
                    "operator": "eq"
                  }
                ]
              }
            },
            {
              "name": "risk_score1_value_3_save_in_dpr_step",
              "actions": [
                {
                  "name": "save_response",
                  "order": 1,
                  "params": {
                    "tag": "risk_score",
                    "attr": "answer",
                    "value": {
                      "type": "value",
                      "value": 3
                    }
                  }
                }
              ],
              "conditions": {
                "all": [
                  {
                    "left": {
                      "type": "attribute",
                      "object_tag": "are_you_compliant_with_gdpr",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    "right": {
                      "type": "value",
                      "value": false
                    },
                    "operator": "eq"
                  }
                ]
              }
            }
          ],
          "events": [
            {
              "name": "save_response",
              "on_tag": "are_you_compliant_with_gdpr",
              "on_type": "field"
            }
          ]
        }
    ```
    
    Add rule to calculate the Overall Risk Score based on step Submission
    
    ```json
    {
          "rules": [
            
            {
              "name": "overall_risk_score_in_dpr_step_10_responses",
              "actions": [
                {
                  "name": "save_response",
                  "order": 1,
                  "params": {
                    "tag": "overall_risk_score",
                    "attr": "answer",
                    "value": {
                      "type": "formulae",
                      "operation": "sum",
                      "variables": [
                        {
                          "type": "attribute",
                          "object_tag": "risk_score",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        {
                          "type": "attribute",
                          "object_tag": "risk_score_DUP_je2nFCXZZ2",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        {
                          "type": "attribute",
                          "object_tag": "risk_score_DUP_nw8jGZSNIU",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        {
                          "type": "attribute",
                          "object_tag": "risk_score_DUP_ZPWE2TNByT",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        {
                          "type": "attribute",
                          "object_tag": "risk_score_DUP_0phkccBmcI",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        {
                          "type": "attribute",
                          "object_tag": "risk_score_DUP_VI2n5sZCmx",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        {
                          "type": "attribute",
                          "object_tag": "risk_score_DUP_wkeaAIZZLs",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        {
                          "type": "attribute",
                          "object_tag": "risk_score_DUP_9huHhXpkmN",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        {
                          "type": "attribute",
                          "object_tag": "risk_score_DUP_IgkGj3NWIR",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        {
                          "type": "attribute",
                          "object_tag": "risk_score_DUP_b2Cd9bm8Lx",
                          "object_type": "response",
                          "object_attribute": "answer"
                        }
                      ]
                    }
                  }
                }
              ],
              "conditions": {
                "all": [
                  {
                    "left": {
                      "type": "attribute",
                      "object_tag": "will_you_collect_store_or_procvPW1YwxL5L",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    "right": {
                      "type": "value",
                      "value": true
                    },
                    "operator": "eq"
                  }
                ]
              }
            },
            {
              "name": "overall_risk_score_in_dpr_step_9_responses",
              "actions": [
                {
                  "name": "save_response",
                  "order": 1,
                  "params": {
                    "tag": "overall_risk_score",
                    "attr": "answer",
                    "value": {
                      "type": "formulae",
                      "operation": "sum",
                      "variables": [
                        {
                          "type": "attribute",
                          "object_tag": "risk_score",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        {
                          "type": "attribute",
                          "object_tag": "risk_score_DUP_je2nFCXZZ2",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        {
                          "type": "attribute",
                          "object_tag": "risk_score_DUP_nw8jGZSNIU",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        {
                          "type": "attribute",
                          "object_tag": "risk_score_DUP_ZPWE2TNByT",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        {
                          "type": "attribute",
                          "object_tag": "risk_score_DUP_VI2n5sZCmx",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        {
                          "type": "attribute",
                          "object_tag": "risk_score_DUP_wkeaAIZZLs",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        {
                          "type": "attribute",
                          "object_tag": "risk_score_DUP_9huHhXpkmN",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        {
                          "type": "attribute",
                          "object_tag": "risk_score_DUP_IgkGj3NWIR",
                          "object_type": "response",
                          "object_attribute": "answer"
                        },
                        {
                          "type": "attribute",
                          "object_tag": "risk_score_DUP_b2Cd9bm8Lx",
                          "object_type": "response",
                          "object_attribute": "answer"
                        }
                      ]
                    }
                  }
                }
              ],
              "conditions": {
                "all": [
                  {
                    "left": {
                      "type": "attribute",
                      "object_tag": "will_you_collect_store_or_procvPW1YwxL5L",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    "right": {
                      "type": "value",
                      "value": false
                    },
                    "operator": "eq"
                  }
                ]
              }
            }
          ],
          "events": [
            {
              "name": "submit_step",
              "on_tag": "data_privacy_questionnaire",
              "on_type": "step"
            }
          ]
        }
    ```
    

### Order Usage

Use order attribute to define the sequence of actions to obtain the desired results. Makes sure all these actions has either no condition or same conditions. If conditions are different then rules will be different so order will not matter.

**Example:** Once Intake form is submitted, below are the actions we want to perform

1. Status Change
2. Enable the supplier Swimlane
3. Provide access to Supplier POC
4. Send the email to Supplier

```json
 {
          "name": "enable_vendor_swimlane_steps_status_change_send_email",
          "actions": [
            {
              "name": "enable_step",
              "order": 1,
              "params": {
                "tag": "welcome_page"
              }
            },
            {
              "name": "enable_step",
              "order": 2,
              "params": {
                "tag": "confirm_submit"
              }
            },
            {
              "name": "update_workflow_v2",
              "order": 3,
              "params": {
                "status": {
                  "type": "value",
                  "value": "Counterparty Registration"
                }
              }
            },
            {
              "name": "save_response",
              "order": 4,
              "params": {
                "tag": "simplifield_or_not",
                "attr": "answer",
                "value": {
                  "type": "value",
                  "value": "Not Simplified"
                }
              }
            },
            {
              "name": "invite_third_party_users",
              "order": 5,
              "params": {
                "emails": [
                  {
                    "type": "attribute",
                    "object_tag": "vendor_primary_contact_email_address",
                    "object_type": "response",
                    "object_attribute": "answer"
                  }
                ],
                "dynamic_group_names": [
                  "Counterparty"
                ]
              }
            }
          ],
          "conditions": {
            "all": [
              {
                "left": {
                  "type": "attribute",
                  "object_tag": "will_this_counterpart_be_requbrsApUIzbk",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "right": {
                  "type": "value",
                  "value": false
                },
                "operator": "eq"
              },
              {
                "left": {
                  "type": "attribute",
                  "object_tag": "is_ib_vogt_required_to_share_eq7LbF18OFs",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "right": {
                  "type": "value",
                  "value": false
                },
                "operator": "eq"
              },
              {
                "left": {
                  "type": "attribute",
                  "object_tag": "threshold_below_or_not",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "right": {
                  "type": "value",
                  "value": "simplified"
                },
                "operator": "is_not"
              },
              {
                "left": {
                  "type": "attribute",
                  "object_tag": "threshold_below_or_not",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "right": {
                  "type": "value",
                  "value": "below"
                },
                "operator": "is_not"
              }
            ]
          }
        }
```

### Independent processes

Create multiple processes instead of accommodating everything in 1 single process. 

Like Onboarding, Recertification, Offboarding, Change Management, Reactivation, all these are different process related to a supplier. 

**Processes that can be initiated from Supplier:** https://flsmidth.certaqa.com/records/entity/0198c623-04ca-70bc-9b56-eefca8e93892/overview

**Processes that can be initiated from Engagement:** https://flsmidth.certaqa.com/records/engagement/0198c634-e05c-7803-8a35-620eb00bb6cf/overview

### Use Facts instead of intermediate fields

### Use settings facts to capture system data

Example:  Send the step completion date to object

Do not save system data into any field

```json
{
                    "workflow_attribute": {
                      "type": "formulae",
                      "operation": "to_date",
                      "variables": [
                        {
                          "type": "attribute",
                          "object_tag": "enhanced_due_diligence",
                          "object_type": "step",
                          "object_attribute": "completed_at"
                        }
                      ]
                    },
                    "data_object_attribute": "last_approved_date"
                  }
```

### Use formulae fact to perform mathematical operations

Example: Calculate the Overall Risk Score

```json
{
      "rules": [
        
        {
          "name": "overall_risk_score_in_dpr_step_10_responses",
          "actions": [
            {
              "name": "save_response",
              "order": 1,
              "params": {
                "tag": "overall_risk_score",
                "attr": "answer",
                "value": {
                  "type": "formulae",
                  "operation": "sum",
                  "variables": [
                    {
                      "type": "attribute",
                      "object_tag": "risk_score",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "risk_score_DUP_je2nFCXZZ2",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "risk_score_DUP_nw8jGZSNIU",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "risk_score_DUP_ZPWE2TNByT",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "risk_score_DUP_0phkccBmcI",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "risk_score_DUP_VI2n5sZCmx",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "risk_score_DUP_wkeaAIZZLs",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "risk_score_DUP_9huHhXpkmN",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "risk_score_DUP_IgkGj3NWIR",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "risk_score_DUP_b2Cd9bm8Lx",
                      "object_type": "response",
                      "object_attribute": "answer"
                    }
                  ]
                }
              }
            }
          ],
          "conditions": {
            "all": [
              {
                "left": {
                  "type": "attribute",
                  "object_tag": "will_you_collect_store_or_procvPW1YwxL5L",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "right": {
                  "type": "value",
                  "value": true
                },
                "operator": "eq"
              }
            ]
          }
        },
        {
          "name": "overall_risk_score_in_dpr_step_9_responses",
          "actions": [
            {
              "name": "save_response",
              "order": 1,
              "params": {
                "tag": "overall_risk_score",
                "attr": "answer",
                "value": {
                  "type": "formulae",
                  "operation": "sum",
                  "variables": [
                    {
                      "type": "attribute",
                      "object_tag": "risk_score",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "risk_score_DUP_je2nFCXZZ2",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "risk_score_DUP_nw8jGZSNIU",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "risk_score_DUP_ZPWE2TNByT",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "risk_score_DUP_VI2n5sZCmx",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "risk_score_DUP_wkeaAIZZLs",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "risk_score_DUP_9huHhXpkmN",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "risk_score_DUP_IgkGj3NWIR",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "risk_score_DUP_b2Cd9bm8Lx",
                      "object_type": "response",
                      "object_attribute": "answer"
                    }
                  ]
                }
              }
            }
          ],
          "conditions": {
            "all": [
              {
                "left": {
                  "type": "attribute",
                  "object_tag": "will_you_collect_store_or_procvPW1YwxL5L",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "right": {
                  "type": "value",
                  "value": false
                },
                "operator": "eq"
              }
            ]
          }
        }
      ],
      "events": [
        {
          "name": "submit_step",
          "on_tag": "data_privacy_questionnaire",
          "on_type": "step"
        }
      ]
    }
```

### Use Clauses for visibility/mandatory/readonly logic for fields

- Example snippet to show and make field mandatory when certain conditions are met

```json
{
          "name": "simplified_no_vendor_warning_required_visibility",
          "actions": [
            {
              "name": "update_field",
              "order": 1,
              "params": {
                "tag": "simplified_no_vendor_warning",
                "is_enabled": {
                  "type": "condition",
                  "clauses": [
                    {
                      "condition": {
                        "all": [
                          {
                            "left": {
                              "type": "attribute",
                              "object_tag": "threshold_below_or_not",
                              "object_type": "response",
                              "object_attribute": "answer"
                            },
                            "right": {
                              "type": "value",
                              "value": "simplified"
                            },
                            "operator": "eq"
                          },
                          {
                            "left": {
                              "type": "attribute",
                              "object_tag": "do_you_approve_this_request_assess_risk",
                              "object_type": "response",
                              "object_attribute": "answer"
                            },
                            "right": {
                              "type": "value",
                              "value": "Return to Counterparty"
                            },
                            "operator": "eq"
                          },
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
                                  "query": "status_counts.SEARCH_COMPLETED",
                                  "source": {
                                    "type": "attribute",
                                    "object_tag": "screening_results_field",
                                    "object_type": "response",
                                    "object_attribute": "answer"
                                  }
                                }
                              ]
                            },
                            "right": {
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
                            "operator": "eq"
                          },
                          {
                            "any": [
                              {
                                "all": [
                                  {
                                    "left": {
                                      "type": "formulae",
                                      "options": {
                                        "default_value": -1
                                      },
                                      "operation": "coalesce",
                                      "variables": [
                                        {
                                          "type": "jmespath",
                                          "query": "total_hits_count",
                                          "source": {
                                            "type": "attribute",
                                            "object_tag": "screening_results_field",
                                            "object_type": "response",
                                            "object_attribute": "answer"
                                          }
                                        }
                                      ]
                                    },
                                    "right": {
                                      "type": "value",
                                      "value": 0
                                    },
                                    "operator": "eq"
                                  },
                                  {
                                    "left": {
                                      "type": "value",
                                      "value": [
                                        "Banks",
                                        "Land Owners"
                                      ]
                                    },
                                    "right": {
                                      "type": "attribute",
                                      "object_tag": "please_specify_the_type_of_counterpart",
                                      "object_type": "response",
                                      "object_attribute": "answer"
                                    },
                                    "operator": "not_contains"
                                  }
                                ]
                              },
                              {
                                "all": [
                                  {
                                    "left": {
                                      "type": "value",
                                      "value": [
                                        "Banks",
                                        "Land Owners"
                                      ]
                                    },
                                    "right": {
                                      "type": "attribute",
                                      "object_tag": "please_specify_the_type_of_counterpart",
                                      "object_type": "response",
                                      "object_attribute": "answer"
                                    },
                                    "operator": "contains"
                                  }
                                ]
                              }
                            ]
                          }
                        ]
                      }
                    }
                  ]
                },
                "is_required": {
                  "type": "condition",
                  "clauses": [
                    {
                      "condition": {
                        "all": [
                          {
                            "left": {
                              "type": "attribute",
                              "object_tag": "do_you_approve_this_request_assess_risk",
                              "object_type": "response",
                              "object_attribute": "answer"
                            },
                            "right": {
                              "type": "value",
                              "value": "Return to Counterparty"
                            },
                            "operator": "eq"
                          }
                        ]
                      }
                    }
                  ]
                }
              }
            }
          ]
        }
```

### More Available Facts in ECA

[](https://www.notion.so/14f23941d69980b78fecdd27f6273d01?pvs=21) 

### Use `api_key_map` instead of  `search_param_json`

Example: Trigger Duplicate check when Create Request step is submitted

Pros: We can use facts instead of saving default values in field 

```json
 {
              "name": "schedule_integration",
              "order": 2,
              "params": {
                "tag": "duplicate_check_field",
                "api_key_map": {
                  "field_tags": {
                    "type": "value",
                    "value": "vendor_legal_entity_name|vendor_dba_doing_business_as_name"
                  },
                  "workflow_id": {
                    "type": "attribute",
                    "object_type": "workflow",
                    "object_attribute": "id"
                  },
                  "check_condition": {
                    "type": "value",
                    "value": "or"
                  },
                  "workflow_kind_tag_2": {
                    "type": "value",
                    "value": "initiate-kyc"
                  },
                  "duplicate_check_value": {
                    "type": "formulae",
                    "options": {
                      "delimiter": "|"
                    },
                    "operation": "concat",
                    "variables": [
                      {
                        "type": "attribute",
                        "object_tag": "vendor_legal_entity_name",
                        "object_type": "response",
                        "object_attribute": "answer"
                      },
                      {
                        "type": "attribute",
                        "object_tag": "vendor_dba_doing_business_as_name",
                        "object_type": "response",
                        "object_attribute": "answer"
                      }
                    ]
                  }
                }
              }
            }
```

### Add Manual Integration Trigger Event when the Integration button are visible on UI

Without this event, the api will throw an error as it will look for `search_param_json` which is not available in the config

```json
 {
      "rules": [
        {
          "name": "get_upstream_data_action_manually",
          "actions": [
            {
              "name": "schedule_integration",
              "order": 1,
              "params": {
                "tag": "get_upstream_data",
                "api_key_map": {
                  "project_id": {
                    "type": "settings",
                    "settings_name": "project_id",
                    "settings_type": "env_var"
                  },
                  "product_filter": {
                    "type": "attribute",
                    "object_tag": "hs_codes_concat",
                    "object_type": "response",
                    "object_attribute": "answer"
                  },
                  "project_entity_id": {
                    "type": "attribute",
                    "object_tag": "peid_text",
                    "object_type": "response",
                    "object_attribute": "answer"
                  }
                }
              }
            }
          ]
        }
      ],
      "events": [
        {
          "name": "manual_integration_trigger",
          "on_tag": "get_upstream_data"
        }
      ]
    }
```

### Minimum use of child workflows

Yes, we have concept to child workflows in OS3, but usage of child workflows should be limited and discuss with `@cet` or `@eca_cust_team`  if you see any use case where child workflows may be needed.

There is alternate for child workflow feature planned and currently development is in progress

### Options for selectable Fields (Single Select, Multi Select etc)

Keep the label , value same for these fields to avoid any issues or discrepancies in workflow data and reports

Incorrect:

```jsx
"options": [
                {
                  "label": "Suggest to Approved Account",
                  "value": "suggest_for_green_list"
                },
                {
                  "label": "Suggest for Red List",
                  "value": "suggest_for_red_list"
                },
                {
                  "label": "Under Investigation",
                  "value": "under_investigation"
                }
              ]
```

Correct:

```jsx
"options": [
                {
                  "label": "Suggest to Approved Account",
                  "value": "Suggest to Approved Account"
                },
                {
                  "label": "Suggest for Red List",
                  "value": "Suggest for Red List"
                },
                {
                  "label": "Under Investigation",
                  "value": "Under Investigation"
                }
              ]
```

### Country Dropdown

We always add Country Name as Label and Country Code as value, which cause issues in reporting. To avoid this issue, Country Name should be Label as well as value in Countries extra-json. 

Create a separate country data map extra json to store the relevant details for each country like its country code, sanctions flag, restricted flag , cpi score etc. 

Then with the help of JINJA , you can capture any attribute for the selected country

Countries Extra JSON: https://ibvogt.certaqa.com/admin/krypton/extrajson/5/change/

Countries Data Map: https://ibvogt.certaqa.com/admin/krypton/extrajson/6/change/

```jsx
{
              "name": "save_response",
              "order": 1,
              "params": {
                "tag": "country_score",
                "attr": "answer",
                "value": {
                  "type": "jinja",
                  "value": "{%- set countries_score = root.fields.what_countries_or_regions_will4j4xxFz4YO.response.answer -%}{%- set countries_list = countries_score.split('~') -%}{%- set cpi_list = [] -%}{%- for country in countries_list -%}{%- set _ = cpi_list.append(extra_json.country_data_map.country_data[country].cpi) -%}{%- endfor -%}{{- cpi_list|min -}}",
                  "extra_json_tags": [
                    "country_data_map"
                  ]
                }
              }
            },
            {
              "name": "save_response",
              "order": 2,
              "params": {
                "tag": "restricted_country_or_not",
                "attr": "answer",
                "value": {
                  "type": "jinja",
                  "value": "{%- set countries_restricted = root.fields.what_countries_or_regions_will4j4xxFz4YO.response.answer -%}{%- set countries_list = countries_restricted.split('~') -%}{%- set restricted_list = [] -%}{%- for country in countries_list -%}{%- set _ = restricted_list.append(extra_json.country_data_map.country_data[country].restricted) -%}{%- endfor -%}{{- restricted_list|join('~') -}}",
                  "extra_json_tags": [
                    "country_data_map"
                  ]
                }
              }
            }
```

### New way of setting Workflow Mapping

`workflow_mapping` had a caveat that if he value is inherited, mapping was not getting set but with new way of setting the mapping this will not be a problem anymore

1. Do not use `workflow_mapping`  attribute for any type of mapping setting.
2. if more than 1 fields are setting any type of mapping, you dont have to save in a intermediate field and then add the rule to set the mapping in that intermediate fields

```json
{
    "name": "update_workflow_v2",
    "params": {
        "name": {<fact expression>},
        "lc_id": {<fact expression>},
        "lc_message": {<fact expression>},
        "external_id": {<fact expression>},
        "lc_duedate": {<fact expression>},
        "status": {<fact expression>},
        "logo": {<fact expression>},
        "business_unit": {<fact expression>},
        "region": {<fact expression>},
        "lc_data": {
            "<key>": {<fact expression>},
            ...
        }
    }
}
```

[{
    "name": "update_workflow_v2",
    "params": {
        "name": {<fact expression>},
        "lc_id": {<fact expression>},
        "lc_message": {<fact expression>},
        "external_id": {<fact expression>},
        "lc_duedate": {<fact expression>},
        "status": {<fact expression>},
        "logo": {<fact expression>},
        "business_unit": {<fact expression>},
        "region": {<fact expression>},
        "lc_data": {
            "<key>": {<fact expression>},
            ...
        }
    }
}](https://www.notion.so/name-update_workflow_v2-params-name-fact-expression-lc_id--18b23941d69981959eafd100066eab32?pvs=21) 

### Combine all rules at one place having common event

On a particular event, if there are more than 1 rule to execute then all rules should be at one place.

- Incorrect way:
    
    ```jsx
    {
          "rules": [
            {
              "name": "manage_entity_type_fields_and_inherit_val_8e6f8608",
              "actions": [
                {
                  "name": "save_response",
                  "order": 2,
                  "params": {
                    "tag": "entity_type_inherit",
                    "attr": "answer",
                    "value": {
                      "type": "attribute",
                      "object_tag": "dba_name",
                      "object_type": "response",
                      "object_attribute": "answer"
                    }
                  }
                }
              ]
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
              "name": "fields_inherit_to_dhl_internal_id",
              "actions": [
                {
                  "name": "save_response",
                  "order": 1,
                  "params": {
                    "tag": "dhl_internal_id_inherit",
                    "attr": "answer",
                    "value": {
                      "type": "attribute",
                      "object_tag": "dhl_internal_id",
                      "object_type": "response",
                      "object_attribute": "answer"
                    }
                  }
                }
              ]
            }
          ],
          "events": [
            {
              "name": "create_workflow"
            }
          ]
        }
    ```
    
- Correct way:
    
    ```jsx
    {
          "rules": [
            {
              "name": "manage_entity_type_fields_and_inherit_val_8e6f8608",
              "actions": [
                {
                  "name": "save_response",
                  "order": 2,
                  "params": {
                    "tag": "entity_type_inherit",
                    "attr": "answer",
                    "value": {
                      "type": "attribute",
                      "object_tag": "dba_name",
                      "object_type": "response",
                      "object_attribute": "answer"
                    }
                  }
                }
              ]
            },
            {
              "name": "fields_inherit_to_dhl_internal_id",
              "actions": [
                {
                  "name": "save_response",
                  "order": 1,
                  "params": {
                    "tag": "dhl_internal_id_inherit",
                    "attr": "answer",
                    "value": {
                      "type": "attribute",
                      "object_tag": "dhl_internal_id",
                      "object_type": "response",
                      "object_attribute": "answer"
                    }
                  }
                }
              ]
            }
          ],
          "events": [
            {
              "name": "create_workflow"
            }
          ]
        }
    ```
    

### JINJA Usage

Limit the use of JINJA. Only use for below scenarios:

1. To capture the attributes from extra json
    
    ```json
    {
                  "name": "save_response",
                  "order": 1,
                  "params": {
                    "tag": "country_score",
                    "attr": "answer",
                    "value": {
                      "type": "jinja",
                      "value": "{%- set countries_score = root.fields.what_countries_or_regions_will4j4xxFz4YO.response.answer -%}{%- set countries_list = countries_score.split('~') -%}{%- set cpi_list = [] -%}{%- for country in countries_list -%}{%- set _ = cpi_list.append(extra_json.country_data_map.country_data[country].cpi) -%}{%- endfor -%}{{- cpi_list|min -}}",
                      "extra_json_tags": [
                        "country_data_map"
                      ]
                    }
                  }
                },
                {
                  "name": "save_response",
                  "order": 2,
                  "params": {
                    "tag": "restricted_country_or_not",
                    "attr": "answer",
                    "value": {
                      "type": "jinja",
                      "value": "{%- set countries_restricted = root.fields.what_countries_or_regions_will4j4xxFz4YO.response.answer -%}{%- set countries_list = countries_restricted.split('~') -%}{%- set restricted_list = [] -%}{%- for country in countries_list -%}{%- set _ = restricted_list.append(extra_json.country_data_map.country_data[country].restricted) -%}{%- endfor -%}{{- restricted_list|join('~') -}}",
                      "extra_json_tags": [
                        "country_data_map"
                      ]
                    }
                  }
                }
    ```
    
2. To calculate Risk Scores
    
    ```json
    {
                  "name": "save_response",
                  "order": 1,
                  "params": {
                    "tag": "kyc_risk_rating",
                    "attr": "answer",
                    "value": {
                      "type": "jinja",
                      "value": "{%- set field_tags = ['country_of_registration','month_and_year_of_incorporation','company_type','does_any_government_entity_pubvaW7KdYKOU', 'are_any_employees_directors_mazIQGn2nRKC','does_any_public_official_standaEwiuKn3gk','please_provide_the_location_of_the_bank','has_the_company_ever_filed_for1TRvS3YgZu', 'does_the_company_have_positivecNqJrBzcaAX','have_there_been_any_recent_chagmsC8TdDiw', 'does_the_company_or_any_companzYEDTWeAhY', 'will_the_company_be_able_to_leRdtnW0TaE5','will_the_company_be_interactintC7mQhOWnu','will_interactions_with_governmWA9e9x4ezV','will_the_company_be_receiving_xbOjSNI2D8', 'does_the_company_use_other_ageSBumEXCP5B','does_the_company_s_activity_foSzhIpAak9m','does_entering_into_an_agreemen9xJz6uR7h1',' does_the_company_have_a_compliAztuMhtTni', 'does_the_company_have_code_of_conduct', 'does_the_company_have_a_whistlDf7CJiJQNw', 'does_the_company_have_in_placepFjLg5a3lR', 'does_the_company_have_controls2Td9OwlgLq', 'does_the_company_have_in_placezJVC1LRcBn', 'has_the_company_or_the_senior_ZnjlgOxgjX', 'does_the_company_have_any_pendBi9f9zwFlM', 'does_the_company_have_data_projCqdvea1r7', 'does_the_company_have_a_data_pKlN0Vqry09', 'does_the_company_have_a_certifIZzHNsJ7cb', 'does_the_company_have_subsidiaxEDIAb3NG8', 'does_the_company_have_any_riskgVWBsWKm5Z', 'does_the_company_maintain_actiN17mTszcOV', 'do_you_have_a_procedure_for_idMsLHuUwCp5', 'does_the_company_conduct_due_dJCOq1447mG', 'does_the_company_have_a_risk_b10nej2YpcJ', 'have_the_company_or_any_of_itsVdKbqTJ9Y1', 'does_the_company_have_a_policy2wrhadST6b', 'does_the_company_comply_with_iCM6zdN9g9O', 'does_the_company_have_an_envirXj6srgE2jB', 'does_the_company_have_a_h_s_po0esbgVqvdX', 'is_the_company_involved_in_anyfCpSDm43Mp', 'what_countries_or_regions_will4j4xxFz4YO', 'risk_score_for_shareholder', 'risk_score_for_directors', 'country_score', 'ukraine_region_cp_kyc_company_registration', 'ukraine_region_cp_kyc_company_bank'] -%}{%- set country_of_registration_field_answer_value = root.fields.country_of_registration.response.answer -%}{%- set bank_country_field_answer_value = root.fields.please_provide_the_location_of_the_bank.response.answer -%}{%- set country_of_services = root.fields.what_countries_or_regions_will4j4xxFz4YO.response.answer.split('~') -%}{%- set company_type_select_field_answer_value = root.fields.company_type.response.answer -%}{%- set business_activites_select_field_answer_value = root.fields.is_the_company_involved_in_anyfCpSDm43Mp.response.answer -%}{%- set online_portal_bool_field_answer_value = root.fields.will_interactions_with_governmWA9e9x4ezV.response.answer -%}{%- set risk_score_for_shareholder_field_answer_value = root.fields.risk_score_for_shareholder.response.answer -%}{%- set risk_score_for_directors_field_answer_value = root.fields.risk_score_for_directors.response.answer -%}{%- set gov_entity_bool_field_answer_value = root.fields.does_any_government_entity_pubvaW7KdYKOU.response.answer -%}{%- set emp_bool_field_answer_value = root.fields.are_any_employees_directors_mazIQGn2nRKC.response.answer -%}{%- set public_official_bool_field_answer_value= root.fields.does_any_public_official_standaEwiuKn3gk.response.answer -%}{%- set bankruptcy_bool_field_answer_value = root.fields.has_the_company_ever_filed_for1TRvS3YgZu.response.answer -%}{%- set positive_debt_equity_bool_field_answer_value = root.fields.does_the_company_have_positivecNqJrBzcaAX.response.answer -%}{%- set recent_changes_bool_field_answer_value = root.fields.have_there_been_any_recent_chagmsC8TdDiw.response.answer -%}{%- set offshore_bank_bool_field_answer_value = root.fields.does_the_company_or_any_companzYEDTWeAhY.response.answer -%}{%- set legally_bind_bool_field_answer_value = root.fields.will_the_company_be_able_to_leRdtnW0TaE5.response.answer -%}{%- set govt_agency_interaction_bool_field_answer_value = root.fields.will_the_company_be_interactintC7mQhOWnu.response.answer -%}{%- set success_fee_bool_field_answer_value = root.fields.will_the_company_be_receiving_xbOjSNI2D8.response.answer -%}{%- set other_agency_bool_field_answer_value = root.fields.does_the_company_use_other_ageSBumEXCP5B.response.answer -%}{%- set restricted_countries_bool_field_answer_value = root.fields.does_the_company_s_activity_foSzhIpAak9m.response.answer -%}{%- set conflict_interest_bool_field_answer_value = root.fields.does_entering_into_an_agreemen9xJz6uR7h1.response.answer -%}{%- set compliance_officer_bool_field_answer_value = root.fields.does_the_company_have_a_compliAztuMhtTni.response.answer -%}{%- set code_of_conduct_bool_field_answer_value = root.fields.does_the_company_have_code_of_conduct.response.answer -%}{%- set whistleblower_bool_field_answer_value = root.fields.does_the_company_have_a_whistlDf7CJiJQNw.response.answer -%}{%- set laundering_bool_field_answer_value = root.fields.does_the_company_have_in_placepFjLg5a3lR.response.answer -%}{%- set controls_bool_field_answer_value = root.fields.does_the_company_have_controls2Td9OwlgLq.response.answer -%}{%- set abac_bool_field_answer_value = root.fields.does_the_company_have_in_placezJVC1LRcBn.response.answer -%}{%- set senior_manager_bool_field_answer_value = root.fields.has_the_company_or_the_senior_ZnjlgOxgjX.response.answer -%}{%- set litigation_bool_field_answer_value = root.fields.does_the_company_have_any_pendBi9f9zwFlM.response.answer -%}{%- set data_protection_policy_bool_field_answer_value = root.fields.does_the_company_have_data_projCqdvea1r7.response.answer -%}{%- set data_protection_officer_bool_field_answer_value = root.fields.does_the_company_have_a_data_pKlN0Vqry09.response.answer -%}{%- set info_system_bool_field_answer_value = root.fields.does_the_company_have_a_certifIZzHNsJ7cb.response.answer -%}{%- set subsidiaries_bool_field_answer_value = root.fields.does_the_company_have_subsidiaxEDIAb3NG8.response.answer -%}{%- set risk_business_bool_field_answer_value = root.fields.does_the_company_have_any_riskgVWBsWKm5Z.response.answer -%}{%- set nord_stream_bool_field_answer_value = root.fields.does_the_company_maintain_actiN17mTszcOV.response.answer -%}{%- set sanctions_risk_bool_field_answer_value = root.fields.do_you_have_a_procedure_for_idMsLHuUwCp5.response.answer -%}{%- set due_diligence_bool_field_answer_value = root.fields.does_the_company_conduct_due_dJCOq1447mG.response.answer -%}{%- set risk_based_bool_field_answer_value = root.fields.does_the_company_have_a_risk_b10nej2YpcJ.response.answer -%}{%- set criminial_offence_bool_field_answer_value = root.fields.have_the_company_or_any_of_itsVdKbqTJ9Y1.response.answer -%}{%- set anit_discrimination_bool_field_answer_value = root.fields.does_the_company_have_a_policy2wrhadST6b.response.answer -%}{%- set iol_std_bool_field_answer_value = root.fields.does_the_company_comply_with_iCM6zdN9g9O.response.answer -%}{%- set env_policy_bool_field_answer_value = root.fields.does_the_company_have_an_envirXj6srgE2jB.response.answer -%}{%- set hs_policy_bool_field_answer_value = root.fields.does_the_company_have_a_h_s_po0esbgVqvdX.response.answer -%}{%- set country_cpi_score = root.fields.country_score.response.answer | int -%}{%- set ukraine_region_cp_kyc_company_registration = root.fields.ukraine_region_cp_kyc_company_registration.response.answer -%}{%- set ukraine_region_cp_kyc_company_bank = root.fields.ukraine_region_cp_kyc_company_bank.response.answer -%}{%- set risk_values = [] -%}{%- if gov_entity_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('High Medium') -%}{%- else -%}{%- set _ =  risk_values.append('Low') -%}{%- endif -%}{%- if emp_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('High Medium') -%}{%- else -%}{%- set _ =  risk_values.append('Low') -%}{%- endif -%}{%- if public_official_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('High Medium') -%}{%- else -%}{%- set _ =  risk_values.append('Low') -%}{%- endif -%}{%- if bankruptcy_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('High Medium') -%}{%- else -%}{%- set _ =  risk_values.append('Low') -%}{%- endif -%}{%- if positive_debt_equity_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('Low') -%}{%- else -%}{%- set _ =  risk_values.append('High') -%}{%- endif -%}{%- if recent_changes_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('Low Medium') -%}{%- else -%}{%- set _ =  risk_values.append('Low') -%}{%- endif -%}{%- if offshore_bank_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('High') -%}{%- else -%}{%- set _ =  risk_values.append('Low') -%}{%- endif -%}{%- if legally_bind_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('High Medium') -%}{%- else -%}{%- set _ =  risk_values.append('Low') -%}{%- endif -%}{%- if govt_agency_interaction_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('High Medium') -%}{%- elif govt_agency_interaction_bool_field_answer_value == 'False' -%}{%- set _ =  risk_values.append('Low') -%}{%- endif -%}{%- if success_fee_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('Low Medium') -%}{%- elif success_fee_bool_field_answer_value == 'False' -%}{%- set _ =  risk_values.append('Low') -%}{%- endif -%}{%- if other_agency_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('Low Medium') -%}{%- elif other_agency_bool_field_answer_value == 'False' -%}{%- set _ =  risk_values.append('Low') -%}{%- endif -%}{%- if restricted_countries_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('High') -%}{%- else -%}{%- set _ =  risk_values.append('Low') -%}{%- endif -%}{%- if conflict_interest_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('High Medium') -%}{%- else -%}{%- set _ =  risk_values.append('Low') -%}{%- endif -%}{%- if compliance_officer_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('Low') -%}{%- else -%}{%- set _ =  risk_values.append('Low Medium') -%}{%- endif -%}{%- if code_of_conduct_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('Low') -%}{%- else -%}{%- set _ =  risk_values.append('High Medium') -%}{%- endif -%}{%- if whistleblower_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('Low') -%}{%- else -%}{%- set _ =  risk_values.append('High Medium') -%}{%- endif -%}{%- if laundering_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('Low') -%}{%- else -%}{%- set _ =  risk_values.append('High Medium') -%}{%- endif -%}{%- if controls_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('Low') -%}{%- elif controls_bool_field_answer_value == 'False' -%}{%- set _ =  risk_values.append('Low Medium') -%}{%- endif -%}{%- if abac_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('Low') -%}{%- else -%}{%- set _ =  risk_values.append('High') -%}{%- endif -%}{%- if senior_manager_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('High') -%}{%- else -%}{%- set _ =  risk_values.append('Low') -%}{%- endif -%}{%- if litigation_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('High Medium') -%}{%- else -%}{%- set _ =  risk_values.append('Low') -%}{%- endif -%}{%- if data_protection_policy_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('Low') -%}{%- else -%}{%- set _ =  risk_values.append('High') -%}{%- endif -%}{%- if data_protection_officer_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('Low') -%}{%- else -%}{%- set _ =  risk_values.append('High Medium') -%}{%- endif -%}{%- if info_system_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('Low') -%}{%- else -%}{%- set _ =  risk_values.append('Low') -%}{%- endif -%}{%- if subsidiaries_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('High') -%}{%- else -%}{%- set _ =  risk_values.append('Low') -%}{%- endif -%}{%- if risk_business_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('High') -%}{%- else -%}{%- set _ =  risk_values.append('Low') -%}{%- endif -%}{%- if nord_stream_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('High') -%}{%- else -%}{%- set _ =  risk_values.append('Low') -%}{%- endif -%}{%- if sanctions_risk_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('Low') -%}{%- else -%}{%- set _ =  risk_values.append('High') -%}{%- endif -%}{%- if due_diligence_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('Low') -%}{%- else -%}{%- set _ =  risk_values.append('High') -%}{%- endif -%}{%- if risk_based_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('Low') -%}{%- elif risk_based_bool_field_answer_value == 'False' -%}{%- set _ =  risk_values.append('High') -%}{%- endif -%}{%- if criminial_offence_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('High') -%}{%- else -%}{%- set _ =  risk_values.append('Low') -%}{%- endif -%}{%- if anit_discrimination_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('Low') -%}{%- else -%}{%- set _ =  risk_values.append('Low Medium') -%}{%- endif -%}{%- if iol_std_bool_field_answer_value == 'True' -%}{%- set _ =  risk_values.append('Low') -%}{%- else -%}{%- set _ = risk_values.append('Low Medium') -%}{%- endif -%}{%- if env_policy_bool_field_answer_value == 'True' -%}{%- set _ = risk_values.append('Low') -%}{%- else -%}{%- set _ = risk_values.append('Low Medium') -%}{%- endif -%}{%- if hs_policy_bool_field_answer_value == 'True' -%}{%- set _ = risk_values.append('Low') -%}{%- else -%}{%- set _ = risk_values.append('Low Medium') -%}{%- endif -%}{%- if extra_json.country_data_map.country_data[country_of_registration_field_answer_value].restricted -%}{%- set _ = risk_values.append('High') -%}{%- elif country_of_registration_field_answer_value == 'Ukraine' and ukraine_region_cp_kyc_company_registration == 'True' -%}{%- set _ = risk_values.append('High') -%}{%- elif country_of_registration_field_answer_value == 'Ukraine' and ukraine_region_cp_kyc_company_registration == 'False' -%}{%- set _ = risk_values.append('High Medium') -%}{%- elif extra_json.country_data_map.country_data[country_of_registration_field_answer_value].cpi <= 55 -%}{%- set _ = risk_values.append('Low Medium') -%}{%- elif extra_json.country_data_map.country_data[country_of_registration_field_answer_value].cpi > 55 -%}{%- set _ = risk_values.append('Low') -%}{%- endif -%}{%- if company_type_select_field_answer_value in extra_json.country_data_map.low_medium_values -%}{%- set _ = risk_values.append('Low Medium') -%}{%- else -%}{%- set _ = risk_values.append('Low') -%}{%- endif -%}{%- if extra_json.country_data_map.country_data[bank_country_field_answer_value].restricted -%}{%- set _ = risk_values.append('High') -%}{%- elif bank_country_field_answer_value == 'Ukraine' and ukraine_region_cp_kyc_company_bank == 'True' -%}{%- set _ = risk_values.append('High') -%}{%- elif bank_country_field_answer_value != country_of_registration_field_answer_value -%}{%- set _ = risk_values.append('High Medium') -%}{%- elif bank_country_field_answer_value not in country_of_services -%}{%- set _ = risk_values.append('High Medium') -%}{%- elif bank_country_field_answer_value == 'Ukraine' and ukraine_region_cp_kyc_company_bank == 'False' -%}{%- set _ = risk_values.append('High Medium') -%}{%- else -%}{%- set _ = risk_values.append('Low') -%}{%- endif -%}{%- set month_and_year_of_incorporation_field_answer_value = root.fields.month_and_year_of_incorporation.response.answer -%}{%- set current_date = today() -%}{%- set twelve_months_ago = (current_date - timedelta(days=365)) -%}{%- if not month_and_year_of_incorporation_field_answer_value -%}{%- set _ = risk_values.append('Low') -%}{%- else -%}{%- set answer_date = (month_and_year_of_incorporation_field_answer_value|strptime('%m/%y')).date() -%}{%- if answer_date >= twelve_months_ago -%}{%- set _ = risk_values.append('High Medium') -%}{%- else -%}{%- set _ = risk_values.append('Low') -%}{%- endif -%}{%- endif -%}{%- if online_portal_bool_field_answer_value == 'True' -%}{%- set _ = risk_values.append('Low') -%}{%- elif online_portal_bool_field_answer_value == 'False' and country_cpi_score > 55 -%}{%- set _ = risk_values.append('High Medium') -%}{%- elif online_portal_bool_field_answer_value == 'False' and country_cpi_score <= 55 -%}{%- set _ = risk_values.append('High') -%}{%- endif -%}{%- if business_activites_select_field_answer_value in extra_json.country_data_map.high_values  -%}{%- set _ = risk_values.append('High') -%}{%- else -%}{%- set _ = risk_values.append('Low') -%}{%- endif -%}{%- if risk_score_for_shareholder_field_answer_value != '' -%}{%- set _ = risk_values.extend(risk_score_for_shareholder_field_answer_value.split('~')) -%}{%- endif -%}{%- if risk_score_for_directors_field_answer_value != '' -%}{%- set _ = risk_values.extend(risk_score_for_directors_field_answer_value.split('~')) -%}{%- endif -%}{%- set medium_risk_value_count = risk_values.count('Low Medium') -%}{%- set high_medium_risk_value_count = risk_values.count('High Medium') -%}{%- set high_risk_value_count = risk_values.count('High') -%}{%- if high_risk_value_count >= 1 -%}3{%- elif high_medium_risk_value_count >= 1 and high_risk_value_count == 0 -%}2{%- elif medium_risk_value_count >= 3 and high_risk_value_count == 0 and high_medium_risk_value_count == 0 -%}2{%- else -%}1{%- endif -%}",
                      "extra_json_tags": [
                        "country_data_map"
                      ]
                    }
                  }
                }
    ```
    

### Converging Rule

Will explain with an example

Eg: When countries field is selected then below are the actions happening

1. Capture CPI Score
2. Capture Restricted Flag
3. Then based on above 3 fields we calculate Threshold value

Problem occurs while calculating the Threshold Value, event on all 3 fields(country, cpi score, restricted flag)  has been added. 

Here is the execution plan:

1. As soon as response is saved in Countries fields, it triggers 2 rule chain
2. 1 rule chain to update CPI score and restricted flag and 1 rule chain to threshold value
3. When rule chain to calculate threshold get triggered , it also looks for cpi score and restricted flag which may not be available due to parallel execution. Hence threshold value  is not as expected. 
4. Once CPI score and restricted flag gets calculated then it triggers the threshold calculation again, but since the rule  has been already executed once in this chain, system skip it.
5. To avoid such problem we have to converge the rule chain.
    1. When countries field is selected then below are the actions happening
        1. Capture CPI Score (order: 1)
        2. Capture Restricted Flag (order: 2)
        3. Add event on restricted flag only for threshold calculation instead of all 3 fields.
        
        ```json
        {
              "rules": [
                {
                  "name": "country_score_restricted_country_or_not_field_save_response",
                  "actions": [
                    {
                      "name": "save_response",
                      "order": 1,
                      "params": {
                        "tag": "country_score",
                        "attr": "answer",
                        "value": {
                          "type": "jinja",
                          "value": "{%- set countries_score = root.fields.what_countries_or_regions_will4j4xxFz4YO.response.answer -%}{%- set countries_list = countries_score.split('~') -%}{%- set cpi_list = [] -%}{%- for country in countries_list -%}{%- set _ = cpi_list.append(extra_json.country_data_map.country_data[country].cpi) -%}{%- endfor -%}{{- cpi_list|min -}}",
                          "extra_json_tags": [
                            "country_data_map"
                          ]
                        }
                      }
                    },
                    {
                      "name": "save_response",
                      "order": 2,
                      "params": {
                        "tag": "restricted_country_or_not",
                        "attr": "answer",
                        "value": {
                          "type": "jinja",
                          "value": "{%- set countries_restricted = root.fields.what_countries_or_regions_will4j4xxFz4YO.response.answer -%}{%- set countries_list = countries_restricted.split('~') -%}{%- set restricted_list = [] -%}{%- for country in countries_list -%}{%- set _ = restricted_list.append(extra_json.country_data_map.country_data[country].restricted) -%}{%- endfor -%}{{- restricted_list|join('~') -}}",
                          "extra_json_tags": [
                            "country_data_map"
                          ]
                        }
                      }
                    }
                  ]
                }
              ],
              "events": [
                {
                  "name": "save_response",
                  "on_tag": "what_countries_or_regions_will4j4xxFz4YO",
                  "on_type": "field"
                }
              ]
            },
            {
              "rules": [
                {
                  "name": "threshold_below_or_not_field_true_save_response",
                  "actions": [
                    {
                      "name": "save_response",
                      "order": 1,
                      "params": {
                        "tag": "threshold_below_or_not",
                        "attr": "answer",
                        "value": {
                          "type": "jinja",
                          "value": "{%- set field_tags = ['kyc_request_type', 'please_specify_the_type_of_counterpart', 'please_provide_the_annual_spend_in_eur', 'country_score', 'restricted_country_or_not', 'risk_score_for_directors', 'risk_score_for_shareholder','ukraine_region_activities','what_countries_or_regions_will4j4xxFz4YO'] -%}{%- set cp_type = root.fields.please_specify_the_type_of_counterpart.response.answer  -%}{%- set country_cpi_score = root.fields.country_score.response.answer | int -%}{%- set annual_spend = root.fields.please_provide_the_annual_spend_in_eur.response.answer | int -%}{%- set request_type = root.fields.kyc_request_type.response.answer  -%}{%- set restricted_country_or_not = root.fields.restricted_country_or_not.response.answer  -%}{%- set risk_score_for_directors = root.fields.risk_score_for_directors.response.answer  -%}{%- set risk_score_for_shareholder = root.fields.risk_score_for_shareholder.response.answer  -%}{%- set ukraine_region_activities = root.fields.ukraine_region_activities.response.answer -%}{%- set what_countries_or_regions_will4j4xxFz4YO = root.fields.what_countries_or_regions_will4j4xxFz4YO.response.answer.split('~') -%}{%- if (cp_type in ['Banks', 'Land Owners'] and request_type == 'No') -%}simplified{%- elif (request_type == 'Yes') -%}Enhanced{%- elif 'True' in restricted_country_or_not.split('~') -%}Enhanced{%- elif 'High' in risk_score_for_directors.split('~') -%}Enhanced{%- elif 'High' in risk_score_for_shareholder.split('~') -%}Enhanced{%- elif 'Ukraine' in what_countries_or_regions_will4j4xxFz4YO and ukraine_region_activities == 'True' -%}Enhanced{%- elif 'Ukraine' in what_countries_or_regions_will4j4xxFz4YO and ukraine_region_activities == 'False' -%}Standard{%- elif 'High Medium' in risk_score_for_directors.split('~') -%} Standard{%- elif 'High Medium' in risk_score_for_shareholder.split('~') -%} Standard{%- elif (cp_type in ['Goods provider'] and country_cpi_score < 56 and annual_spend < 25000 and request_type == 'No') or (cp_type in ['Goods provider'] and country_cpi_score > 55 and annual_spend < 100000 and request_type == 'No') or (cp_type in ['Service providers', 'Individual Freelancers Only', 'Agents'] and country_cpi_score < 56 and annual_spend < 10000 and request_type == 'No') or (cp_type in ['Service providers', 'Individual Freelancers Only', 'Agents'] and country_cpi_score > 55 and annual_spend < 50000 and request_type == 'No') -%}below{%- elif (cp_type in ['Goods provider'] and country_cpi_score < 56 and annual_spend >= 25000 and annual_spend <= 500000 and request_type == 'No') or (cp_type in ['Goods provider'] and country_cpi_score > 55 and annual_spend >= 100000 and annual_spend <= 1000000 and request_type == 'No') or (cp_type in ['Service providers', 'Individual Freelancers Only'] and country_cpi_score < 56 and annual_spend >= 10000 and annual_spend <= 100000 and request_type == 'No') or (cp_type in ['Service providers', 'Individual Freelancers Only'] and country_cpi_score > 55 and annual_spend >= 50000 and annual_spend <= 500000 and request_type == 'No') -%}simplified{%- elif (cp_type in ['Goods provider'] and country_cpi_score < 56 and annual_spend > 500000 and request_type == 'No') or (cp_type in ['Goods provider'] and country_cpi_score > 55 and annual_spend > 1000000 and request_type == 'No') or (cp_type in ['Service providers', 'Individual Freelancers Only'] and country_cpi_score < 56 and annual_spend > 100000 and request_type == 'No') or (cp_type in ['Service providers', 'Individual Freelancers Only'] and country_cpi_score > 55 and annual_spend > 500000 and request_type == 'No')or (cp_type in ['Agents'] and country_cpi_score < 56 and annual_spend >= 10000 and request_type == 'No') or (cp_type in ['Agents'] and country_cpi_score > 55 and annual_spend >= 50000 and request_type == 'No') -%}standard{%- endif -%}"
                        }
                      }
                    }
                  ],
                  "conditions": {
                    "any": [
                      {
                        "all": [
                          {
                            "left": {
                              "type": "attribute",
                              "object_tag": "kyc_request_type",
                              "object_type": "response",
                              "object_attribute": "answer"
                            },
                            "right": {
                              "type": "value",
                              "value": "No"
                            },
                            "operator": "eq"
                          },
                          {
                            "left": {
                              "type": "attribute",
                              "object_tag": "please_specify_the_type_of_counterpart",
                              "object_type": "response",
                              "object_attribute": "answer"
                            },
                            "right": {
                              "type": "value",
                              "value": ""
                            },
                            "operator": "is_not"
                          },
                          {
                            "left": {
                              "type": "attribute",
                              "object_tag": "please_provide_the_annual_spend_in_eur",
                              "object_type": "response",
                              "object_attribute": "answer"
                            },
                            "right": {
                              "type": "value",
                              "value": ""
                            },
                            "operator": "is_not"
                          },
                          {
                            "left": {
                              "type": "attribute",
                              "object_tag": "what_countries_or_regions_will4j4xxFz4YO",
                              "object_type": "response",
                              "object_attribute": "answer"
                            },
                            "right": {
                              "type": "value",
                              "value": []
                            },
                            "operator": "is_not"
                          }
                        ]
                      },
                      {
                        "all": [
                          {
                            "left": {
                              "type": "attribute",
                              "object_tag": "kyc_request_type",
                              "object_type": "response",
                              "object_attribute": "answer"
                            },
                            "right": {
                              "type": "value",
                              "value": "Yes"
                            },
                            "operator": "eq"
                          }
                        ]
                      }
                    ]
                  }
                }
              ],
              "events": [
               {
                  "name": "save_response",
                  "on_tag": "restricted_country_or_not",
                  "on_type": "field"
                },
                ...
              ]
            }
        ```
        

### Duplicate check on objects in workflows

Since objects are the source of truth and multiple workflows act on single object, latest information reside at object. While the logical and active components have shifted to SDOs, current search and duplicate check operations are still performed on the Workflow entity. This can result in misleading information—for example, a workflow may display as "Approved" even if the supplier has been off-boarded or their status has changed. Such inconsistencies can confuse users and hinder their ability to make informed decisions, as the actual, up-to-date status of a supplier may not be visible in workflows duplicate check.

1. **Duplicate Search on object across instance**
    1. Identify Duplicate Supplier. This will perform duplicate search across  the instance for the mentioned object. In below example, it will perform duplicate search for all Suppliers in the system
    2. Example: 
        
        ```json
        
        {
            "tag": "integration_field_tag",
            "object_tag": "supplier_object_type",
            "logic": {
                "operator": "AND",
                "conditions": [{"field": "object_name", "match_type": "icontains", "required": True}],
            },
            "values": {"object_name": {"type": "value", "value": "Analog Devices"}},
            "object_status": ["object_status_active_tag"],
           
        }
        
        ```
        
2. **Duplicate Search on objects in Hierarchical order**
    1. **Duplicate Search within immediate related object:** Identify Duplicate Engagements within a supplier or immediate related object. This will perform duplicate search within the immediate related object of the mentioned object. In below example, it will search for all the engagements under a particular supplier
        
        ```json
        {
            "tag": "integration_field_tag",
            "object_tag": "engagement_object_type",
            "logic": {
                "operator": "AND",
                "conditions": [{"field": "object_name", "match_type": "icontains", "required": True}],
            },
            "values": {"object_name": {"type": "value", "value": "Analog Devices - Hardware"}},
            "object_status": ["object_status_active_tag"],
            "hierarchy": {"type": "data_object_reference", "value": "root"},
        }
        ```
        
    2. **Duplicate Search within a particular hierarchy path:** This allows to define the path under which system has to perform the duplicate check
        1. Identify duplicate address within an Supplier. **`Supplier —> Engagement —> Address.`**   This will perform duplicate search on address that are linked with Engagement Object under a particular Supplier Object
            
            ```json
            
            {
                "tag": "integration_field_tag",
                "object_tag": "address_object_type",
                "logic": {
                    "operator": "AND",
                    "conditions": [{"field": "object_name", "match_type": "icontains", "required": True}],
                },
                "values": {"object_name": {"type": "value", "value": "Pune12"}},
                "object_status": ["object_status_active_tag"],
                "hierarchy": {"type": "data_object_reference", "value": "engagement", "relation_path": "entity"},
            }
            
            ```
            
        2. Identify duplicate Bank within an Engagement. **`Supplier —> Engagement —> Address --> Bank`.**  This will perform duplicate search on bank object that are linked with address object under a particular Engagement, even though the root object in the hierarchy is Supplier.
            
            ```json
            {
                "tag": "integration_field_tag",
                "object_tag": "address_object_type",
                "logic": {
                    "operator": "AND",
                    "conditions": [{"field": "object_name", "match_type": "icontains", "required": True}],
                },
                "values": {"object_name": {"type": "value", "value": "Pune12"}},
                "object_status": ["object_status_active_tag"],
                "hierarchy": {"type": "data_object_reference", "value": "address", "relation_path": "engagement"},
            }
            
            ```
            

### Clauses vs Conditions

1. **Conditions:** System evaluates conditions first and if it gets satisfied only then execute the action. Helps in preventing the rule executions if scenario is not satisfied.
2. Clauses: System triggers the action first and only then evaluate the conditions as these are written inside the actions. System registers the action triggered even though the conditions are not getting satisfied

### New Status Indicator Rules

There are now 6 Indicator Flag that are support to highlight the risk, score or any other flags. The configuration has been changed for the same to allow use of the same rule at multiple places if logic is same. For more details you can refer below doc:

[Indicator Rules](https://www.notion.so/Indicator-Rules-24e23941d699801a965dee02909f2090?pvs=21) 

## ❗When, Why and How to create and use Records? 📃

### Why?

1. Objects are used to store the summarized view of workflow data at one place.
    1. Basic Information, Risk Details Summary, Financial Details Summary in 1 view 
        
        ![image.png](image.png)
        
        ![image.png](image%201.png)
        
2. It is also used to provide linking and navigation between different processes easily instead of navigating through parent child hierarchy. 
    1. Start an engagement , update supplier details, offboard suppliers
        
        ![image.png](image%202.png)
        
3. Allows end users to start from the point that is needed for their use from home page
    
    ![image.png](image%203.png)
    

### When?

Objects should be used when there is lifecycle of that process after the final decision is made like after initial engagement is approved you can recertification, update details, enable monitoring, put on hold for payment due, deactivate, offboard etc 

### How?

- Create BE Schema
    1. Types are the OS3 object field primitives: string, url, boolean, datetime, number, file, relationship types foreign_key and many_to_many 
    2. Only one owner field is allowed in a data object schema
    3. Use integers, arrays of integers, etc., exactly as the base types specify for relationship fields 
        1. Many-Many
            
            ```jsx
            {
                "properties": {
                    "items": {
                       "type": "array",
                       "items": {"type": "integer"},
                       "x-relationship": {
                           "to_object_type": "product", // assume this is an existing object type
                           "relationship_type": "ManyToMany",
                           "reverse_relation_name": "sites"
                       }
                    }
                }
            }
            ```
            
        2. One-Many
            
            ```jsx
            {
                "properties": {
                    "entity": {
                       "type": "integer",
                       "x-relationship": {
                           "to_object_type": "entity", // assume this is an existing object type
                           "relationship_type": "ForeignKey",
                           "reverse_relation_name": "engagements"
                       }
                    }
                }
            }
            ```
            
    4. In the schema details of a field, you can add `indexed: True` so that on BE that particular data point can be indexed for better performance in various scenarios but limit on numbers
        
        ```jsx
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
              "type": "string",
              "indexed": true
            }
          }
        }
        ```
        
    5. BE Schema Examples:
        
        ```json
        {
          "properties": {
            "tags_obj": {
              "type": "array",
              "items": {
                "type": "string"
              }
            },
            "legal_name": {
              "type": "string",
              "indexed": true
            },
            "contact_email": {
              "type": "string"
            },
            "hs_codes_objt": {
              "type": "array",
              "items": {
                "type": "string"
              },
              "indexed": true
            },
            "direct_risks_obj": {
              "type": "array",
              "items": {
                "type": "string"
              },
              "indexed": true
            },
            "supplier_contact": {
              "type": "string"
            },
            "site_countries_obj": {
              "type": "array",
              "items": {
                "type": "string"
              },
              "indexed": true
            },
            "upstream_risks_obj": {
              "type": "array",
              "items": {
                "type": "string"
              },
              "indexed": true
            },
            "internal_supplier_id": {
              "type": "string",
              "indexed": true
            },
            "screening_request_ids": {
              "type": "screening",
              "items": {
                "type": "string"
              }
            },
            "upstream_countries_obj": {
              "type": "array",
              "items": {
                "type": "string"
              },
              "indexed": true
            },
            "upstream_risk_updated_for_doc": {
              "type": "string"
            },
            "direct_risk_factors_for_doc_obj": {
              "type": "string"
            }
          }
        }
        
        {
          "properties": {
            "product": {
              "type": "integer",
              "x-relationship": {
                "to_object_type": "scrm_item",
                "relationship_type": "ForeignKey",
                "reverse_relation_name": "product_constituents"
              }
            },
            "comp_desc": {
              "type": "string",
              "indexed": true
            },
            "component": {
              "type": "integer",
              "x-relationship": {
                "to_object_type": "scrm_item",
                "relationship_type": "ForeignKey",
                "reverse_relation_name": "parent_products"
              }
            },
            "comp_hs_code": {
              "type": "string",
              "indexed": true
            },
            "product_desc": {
              "type": "string",
              "indexed": true
            },
            "product_hs_code": {
              "type": "string",
              "indexed": true
            }
          }
        }
        ```
        
- Create FE Schema
    1. A JSON config that tells the FE how to render object Lists and Details.
    2. Separate from the back-end object schema. It controls sections, field order, widths, formats, navigation, and labels
    3. Key parts
        1. List View Configuration (`list`)
            1. Controls the table view of multiple data objects
            2. `fields`: Array of field identifiers determining which columns to display and their order
            3. array of tags for columns on the object list page
        2. Detail View Configuration (`detail`)
            1. Section Configuration (`detail.sections`)
                1. Controls the single object detailed view
                2. Organized into sections for logical grouping
                3. Each section can contain multiple fields with specified widths
                4. Contains tabs for displaying related objects and their relationships
                5. Same as creating a section
                    1. `fields: [{ tag: "screening", width: "1" }]`
                        1. The tag must be always be and have `screening` only to make sure we show the screening table only in that specific section.
                        2. The width should be set to `1` to make sure it is taking up the full width
                - Field Width Options
                    
                    Fields can be configured with the following width options:
                    
                    - `"1/3"`: One-third of the container width
                    - `"1/2"`: Half of the container width
                    - `"2/3"`: Two-thirds of the container width
                    - `"1"`: Full container width
            2. Tabs Configuration (`detail.tabs`)
                1. Configures navigation to related object views
                2. Each tab requires:
                    1. `label`: Display text for the tab
                    2. `id`: Unique identifier for the tab
                    3. `path`: Relationship path to the related object data
                    4. Optional
                        1. `initializer_workflow_kind`: Shows “Add” button to initiate a workflow either for creating or updating the necessary related objects
                        2. *This is not applicable for screening tab*
                3. For showing the screening tab
                    1. `id: "screening"`: This must be always be screening. Should not be changed. As this is used by the system
                    2. `path: "<field_tag_of_object>"`: This must have the field tag which contains the request ids for screening.
                    3. The field tag must be of type `Array<string>` 
                    4. `label: "Screening"`: This can be any string which we want to display as tab name
        3. Field Definitions (`fields`)
            1. Central repository of field-specific configurations
            2. Defines how each field should be displayed and formatted
            3. **Screening (Third party screening table) Field**
                1. UI schema
                    1. `path: "<field_tag_of_object>"`: This must have the field tag which contains the request ids for screening.
                    2. `type: “screening”`: This must be always be screening. Should not be changed. As this is used by the system
            4. **Time-Series Visualization(to show time series graph)**
                1. UI Schema
                    1. `x_axis`: Used to add label specific to x axis.
                        1. Optional
                        2. Might include other customisation later (if required)
                    2. `y_axis`: Used to add label specific to y axis
                        1. Optional
                        2. Might include other customisation later (if required)
                    3. `data_points`: List of object
                        1. Required
                            1. `color` 
                                1. Optional
                                2. Color of the specific data point in the graph
                            2. `label` 
                                1. Optional
                                2. Label for the data point. This is displayed in popover when hovered on the data point
                            3. `value`
                                1. Required
                                2. Key of monitored data point (eg: ESG_GOV_SCORE)
                                3. This is used in the payload to get the necessary data
                    4. `identifier_field`: Unique identifier
                        1. Required
                        2. This is used in the payload to get the necessary data
        4. Navigation Configuration(`navigation`)
            - Controls the navigation view of the object types in the navigation drawer
            - `enabled`: Boolean value determining whether to show the object type in the navigation drawer
            - `order`: Number value starting from `1` to sort the object types in the desired order
        5. Display Names (display_names)
            1. Singular: Human Readable Name for any Object Type
            2. Plural: Human Readable Plural Name for any Object Type
        6. Hide fields from Object’s Activity Logs
            1. To hide fields from Object activity logs, add an exclusion list in the Object Type’s UI schema.
                1. In the UI schema for the object type, add activity_logs_excluded_fields with the list of object field tags you want to suppress in the Activity Logs panel.
                2. This only affects visibility in the UI. Logs are still stored on the backend and can be re-shown by removing the fields from the list.
                3. You can add or remove fields anytime; previously logged changes will reappear if you remove them from the exclusion list.
        7. Breadcrumbs(Linear Hierarchy)
            1. The `breadcrumbs` property is a **dot-separated string** that represents the object hierarchy **from top (root) to bottom (leaf)**:
                - `"parent_object_type.child_object_type.current_object_type"`
                - Sample - `“entity.engagement.insurance”`
        8. Views In Workflows Tab
            1. The Workflow Views feature allows users to filter workflows into organized categories using a tabbed interface. This helps users quickly find specific types of workflows related to OS3 object creation or updates.
                1. **Tabbed Filtering**: Display workflow categories as clickable tabs
                2. **Smart Overflow**: Excess tabs automatically move to a "See More" dropdown
                3. **Configurable Tab Display**: Control how many tabs show before dropdown
            2. Add the `workflows` section under `detail` in your UI schema:
                
                
                | Property | Type | Required | Description |
                | --- | --- | --- | --- |
                | `views` | `WorkflowViewsConfig` | Yes | Configuration object containing views list and display settings |
                | `views.list` | `Array<WorkflowView>` | Yes | Array of workflow view definitions |
                | `views.max_visible_view_tabs` | `number` | No | Maximum number of tabs to show before using dropdown (default: 3 |
                
                ```json
                {
                  "detail": {
                    "sections": [
                      // ... your existing sections
                    ],
                    "workflows": {
                      "views": {
                        "list": [
                          {
                            "label": "Prohibit Engagement",
                            "kind_tag": "prohibit-engagement"
                          },
                          {
                            "label": "Add New Bank",
                            "kind_tag": "add-new-bank"
                          }
                        ],
                        "max_visible_view_tabs": 3
                      }
                    }
                  }
                }
                
                ```
                
            
    4. FE Schema:
        
        ```json
        {
          "list": {
            "fields": [
              "dba_obj",
              "business_central_id",
              "website_obj",
              "email_address_obj",
              "vendor_risk_rating_obj",
              "last_approved_date",
              "contract_expiration_date",
              "request_for_obj",
              "region_obj",
              "counterparty_type_obj",
              "counterparty_i_o_obj",
              "counterparty_country_obj",
              "requestor_name",
              "requestor_email",
              "combined_comp_cham_emails",
              "screening_request_ids",
              "counterparty_country_obj_two",
              "last_offboarding_decision_date"
            ]
          },
          "detail": {
            "tabs": [
              {
                "id": "director",
                "path": "directors",
                "label": "Directors"
              },
              {
                "id": "shareholder",
                "path": "shareholders",
                "label": "Shareholders"
              },
              {
                "id": "screening",
                "path": "screening_request_ids",
                "label": "Screening"
              }
            ],
            "sections": [
              {
                "title": "Overview",
                "fields": [
                  {
                    "tag": "legal_entity_name_obj",
                    "width": "1/2"
                  },
                  {
                    "tag": "dba_obj",
                    "width": "1/2"
                  },
                  {
                    "tag": "website_obj",
                    "width": "1/2"
                  },
                  {
                    "tag": "email_address_obj",
                    "width": "1/2"
                  },
                  {
                    "tag": "counterparty_country_obj",
                    "width": "1/2"
                  },
                  {
                    "tag": "requestor_name",
                    "width": "1/2"
                  },
                  {
                    "tag": "requestor_email",
                    "width": "1/2"
                  },
                  {
                    "tag": "business_central_id",
                    "width": "1/2"
                  },
                  {
                    "tag": "screening_request_ids",
                    "width": "1/2"
                  }
                ]
              },
              {
                "title": "KYC Summary",
                "fields": [
                  {
                    "tag": "region_obj",
                    "width": "1/2"
                  },
                  {
                    "tag": "amount_in_eur_obj",
                    "width": "1/2"
                  },
                  {
                    "tag": "counterparty_i_o_obj",
                    "width": "1/2"
                  },
                  {
                    "tag": "request_for_obj",
                    "width": "1/2"
                  },
                  {
                    "tag": "counterparty_type_obj",
                    "width": "1/2"
                  },
                  {
                    "tag": "vendor_risk_rating_obj",
                    "width": "1/2"
                  },
                  {
                    "tag": "last_approved_date",
                    "width": "1/2"
                  },
                  {
                    "tag": "contract_expiration_date",
                    "width": "1/2"
                  },
                  {
                    "tag": "counterparty_country_obj_two",
                    "width": "1/2"
                  }
                ]
              }
            ],
            "workflows": {
              "views": {
                "list": [
                  {
                    "label": "KYC",
                    "kind_tag": "initiate-kyc"
                  },
                  {
                    "label": "Offboarding",
                    "kind_tag": "offboard"
                  },
                  {
                    "label": "Recertification",
                    "kind_tag": "recertification"
                  }
                ],
                "max_visible_view_tabs": 2
              }
            }
          },
          "fields": {
            "dba_obj": {
              "title": "Doing Business As(DBA) Name"
            },
            "screening": {
              "path": "screening_request_ids",
              "type": "screening",
              "title": "Screening"
            },
            "region_obj": {
              "title": "Region/Countries"
            },
            "website_obj": {
              "title": "Counterparty Website"
            },
            "requestor_name": {
              "title": "Name of the Requestor"
            },
            "request_for_obj": {
              "title": "Is this an M&A or JV transaction (including buying/selling a solar project)?"
            },
            "requestor_email": {
              "title": "Email of the Requestor"
            },
            "amount_in_eur_obj": {
              "type": "currency",
              "title": "Amount in EUR",
              "format": "EUR"
            },
            "email_address_obj": {
              "title": "Counterparty Email Address"
            },
            "last_approved_date": {
              "title": "Last Approved Date"
            },
            "business_central_id": {
              "title": "Business Central ID"
            },
            "counterparty_i_o_obj": {
              "title": "Is Counterparty Individual/Company?"
            },
            "counterparty_type_obj": {
              "title": "Counterparty Type"
            },
            "legal_entity_name_obj": {
              "title": "Counterparty Legal Name"
            },
            "contract_expiration_date": {
              "title": "Contract Expiration Date/Transaction End Date"
            },
            "counterparty_country_obj": {
              "title": "Counterparty Country"
            }
          },
          "navigation": {
            "order": 1,
            "enabled": true
          },
          "display_names": {
            "plural": "KYCs",
            "singular": "KYC"
          },
          "activity_logs_excluded_fields": [
            "offboard_or_not",
            "screening_request_ids",
            "combined_comp_cham_emails"
          ]
        }
        ```
        
- Add Object Statuses
    1. Each object type can have a status (e.g., Active, Inactive, Approved).
        1. Properties
            - `tag` → this is a unique property
                - Once created, you can’t change it
            - `name` → multi-lingual. This would be shown in UI
            - `color_code` → 6 digit color hex code without `#` prefix e.g `ffffff`
    2. Object list page: Status column.
    3. Object details header: Status chip next to the menu.
- Configure Object-Workflow Relationship
    
    OS3 treats “objects” (Structured Data Objects/records) and “workflows” as first-class entities. Their relationship is configurable so the platform knows which workflows act on which objects, which objects are required to start workflows, and how workflows create or link objects.
    
    1. Workflow will create the object
        1. The workflow, when submitted, creates a new object instance. Example: Entity workflow will create the Entity Object
        2. Reference Example: https://ibvogt.certaqa.com/admin/object_model/objecttypeworkflowkindrelation/3/change/
    2. Object is required to start the workflow
        1. The workflow must be initiated in the context of an existing object. The starter flow prompts users to search/select the object. E.g., “Start Engagement” requires a Supplier; “Start NCR” requires an Counterparty.
        2. Reference Example: https://ibvogt.certaqa.com/admin/object_model/objecttypeworkflowkindrelation/5/change/
    3. `allowed_status_tags`: Can be used to restrict starting workflows from an object and to filter object pickers
        1. you can restrict the workflow actions on a record (i.e. new workflows that can be started from inside object instance) by record status
        2. Engagement workflow can only be started if supplier object is in approved status
        3. Example Snippet:
            1. https://ibvogt.certaqa.com/admin/object_model/objecttypeworkflowkindrelation/5/change/
            
            ```json
            {
              "object_reference": "kyc",
              "allowed_status_tags": [
                "active"
              ]
            }
            ```
            
    4. Restrict Creation of 1 active workflow per kind on a Object
        
        ```json
        {
         "allow_multiple_active_workflows": False //Optional but required if restriction is needed,
         "multiple_active_workflows_conflict_message": "Custom Message String" //Default Error is Raised Unless this message is set.
        }
        ```
        
- Static Users Groups Access and Permission
    - Assign Static Groups to Objects
        
        To allow static users to have access to objects, add the group id in the `Groups` attributes. 
        
        Reference Example: https://ibvogt.certaqa.com/admin/object_model/objecttype/5/change/
        
    - Add Roles
        1. Roles are containers for permissions. They define what a user is allowed to do across modules and object types. Roles has to map with Groups to make them work. Roles helps in preventing users to access confidential Informations.
        2. **Example:** Business Requestor Group has access to Engagement Object Type but not all sections of Engagement Object should be visible to Business Requestor.
            1. Group config will provide the access to Business Requestor Users on Engagement Object and Roles config will make sure that they only see particular sections.
        3. Defining and assigning Roles
            1. Defining Roles: To add Roles, navigate to Admin Panel > Roles >Add Roles. https://ibvogt.certaqa.com/admin/krypton/role/
            2. Map Role to Group: Once Role is added, map it to the group as per the need. https://ibvogt.certaqa.com/admin/auth/group/30/change/?_changelist_filters=q%3Dgovernance
            3. Section Role Mapping: Add the mapping of Section and Role, to determine which user can see that section. https://ibvogt.certaqa.com/admin/object_model/objecttype/5/change/
        
- Search and Filter on Object Fields
    
    To enable search and filter on the object fields, you can use `Filter Config` . 
    
    1. You can specify which fields will be searchable and which field will be filterable.
    2. To make fields filterable, you need to add `indexed:true` to the fields, but don’t overdo it.
        1. There are 2 types of filtering you can add on fields:
            1. Single Select
            2. Multi Select
        2. Date Columns are by default filterable  if `indexed:true` is added.
    3. Sorting is by default applicable for all numeric and date field
    4. Example Snippet:
        
        ```json
        {
          "multi_select": {
            "hs_codes_objt": {
              "option_url": "hs_codes"
            },
            "direct_risks_obj": {
              "option_url": "risk_factors"
            },
            "site_countries_obj": {
              "option_url": "sayari_countries"
            }
          },
          "single_select": {
            "upstream_risks_obj": {
              "option_url": "risk_factors"
            },
            "upstream_countries_obj": {
              "option_url": "sayari_countries"
            }
          },
          "search_fields": [
            "supplier_contact",
            "contact_email",
            "tags_obj"
          ]
        }
        ```
        
    
- Add Duplicate check on objects
    
    Prevents creating redundant objects by checking existing objects during the object creation. If object exist it link the object with current workflow, otherwise system will create a new object and link it.
    
    1. Add Duplicate Check Condition in Duplicate Check Config under Object Types
        1. Reference Example: https://google.sayariguidestaging.com/admin/object_model/objecttype/5/change/
    2. Add `duplicate_check_context` in sync_data_object if you want filtering criteria on duplicate check, it is not present system which check across the system
        
        <aside>
        💡
        
        This is taken into account only when `duplicate check config` is configured at object type level and `ENABLE_DATA_OBJECT_PROXY_TABLES` constance feature toggle is enabled.
        
        </aside>
        
        1. Add Filter status to identify duplicate objects.
            1. If you want to create or link  Objects with particular status then add the status filter. System will check objects in that particular status and link if exists otherwise create a new object.
                1. Example: Create or link Suppliers that are currently Active. There is no point in linking the offboarded suppliers. You can provide more than 1 status in the list.
                    
                    ```json
                    {
                        "object_status": ["active"]
                    }
                    ```
                    
        2. Identify Duplicate Objects within Hierarchy
            1. if you want to identify duplicate objects within hierarchy then add the root object from where system has to start.
                1. **Example:** identify Duplicate Addresses within a Supplier 
                    
                    ```json
                    {
                        "parent_object_reference": "entity",
                        "relation_path": "addresses"
                    }
                    ```
                    
            2. Add object status filter along with hierarchy filter
                1. Example: Identify Duplicate Active Addresses within a supplier
                    
                    ```json
                    // In this case if we want to filter on objects with `active` status
                    {
                        "parent_object_reference": "entity",
                        "relation_path": "addresses",
                        "object_status": ["active"]
                    }
                    ```
                    
- Sync Data Object
    
    The Sync Data Object Action allows you to create or update a data object by syncing values from workflow fields and additional mappings. This action is particularly useful when you want to maintain data consistency between workflow fields and data objects. System will create the object if it does not exist or update the object if it exist. This is allowed on `submit_step`, `create_object` or `update_object` events.
    
    - Create Supplier Object with no root object linking
        
        ```json
        {
          "name": "sync_data_object",
          "order": 10,
          "params": {
            "data_mapping": [
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "legal_business_name_b665e285",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "legal_name"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "supplier_id",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "internal_supplier_id"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "supplier_contacts_name_inh",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "supplier_contact"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "supplier_contacts_email_inh",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "contact_email"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "country_3_code_labels",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "site_countries_obj"
              }
            ],
            "data_object_name": {
              "type": "attribute",
              "object_tag": "legal_business_name_b665e285",
              "object_type": "response",
              "object_attribute": "answer"
            },
            "data_object_type": "supplier",
            "data_object_status": "survey_in_progress",
            "data_object_reference": "supplier"
          }
        }
        ```
        
    - Create Engagement Object under Supplier Object
        
        ```json
        {
          "name": "sync_data_object",
          "order": 1,
          "params": {
            "data_mapping": [
              {
                "workflow_attribute": {
                  "type": "data_object_reference",
                  "value": "entity"
                },
                "data_object_attribute": "entity"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "legal_business_name_17243976404907880",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "legal_business_name"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "dba_17243976841288610",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "dba"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "invoice_and_payment_currency",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "invoice_and_payment_currency"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "payment_terms_17253712402282122",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "payment_terms"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "estimated_spend_for_next_12_months_dkk",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "estimated_spend_for_next_12_months_dkk"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "company_code_of_the_buying_entity_17253704185662970",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "company_code_of_the_buying_entity"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "company_code_of_the_buying_entity_country",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "company_code_of_the_buying_entity_country"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "one_time_supplier",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "one_time_supplier"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "supplier_end_date_if_short_term_supplier",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "one_time_supplier_date"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "business_line_indirect_category_17253704185668500",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "supplier_business_area"
              },
              {
                "workflow_attribute": {
                  "type": "formulae",
                  "options": {
                    "default_value": ""
                  },
                  "operation": "coalesce",
                  "variables": [
                    {
                      "type": "attribute",
                      "object_tag": "gst_17261456367698140",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "gst_hst_pst_17261456402499508",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "ein_ssn_17261456440313150",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "rfc_number_17261456469977090",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "abn_17261456501465910",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "abr_17261456529993530",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "vat_17261456561740380",
                      "object_type": "response",
                      "object_attribute": "answer"
                    },
                    {
                      "type": "attribute",
                      "object_tag": "pending_tax_ids",
                      "object_type": "response",
                      "object_attribute": "answer"
                    }
                  ]
                },
                "data_object_attribute": "tax_id"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "primary_contact_person_name_17259496804518620",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "primary_contact_name"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "email_17259496831909630",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "primary_contact_email"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "phone_number_17259496876358650",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "primary_contact_phone"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "tax_country_17261456338991820",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "tax_country"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "supplier_number",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "supplier_num"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "pay_group",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "payment_group"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "migrated_flag",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "record_type"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "direct_category_17253704185673170",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "direct_category"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "indirect_category_17253704185678040",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "indirect_category"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "indirect_sub_category_17253704185682508",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "indirect_subcategory_main"
              },
              {
                "workflow_attribute": {
                  "type": "attribute",
                  "object_tag": "indirect_sub_category_3",
                  "object_type": "response",
                  "object_attribute": "answer"
                },
                "data_object_attribute": "indirect_subcategory_sub"
              },
              {
                "workflow_attribute": {
                  "type": "settings",
                  "settings_name": "basic_information_17243972573303080",
                  "settings_type": "step_submitter_email"
                },
                "data_object_attribute": "requestor_email"
              }
            ],
            "data_object_name": {
              "type": "attribute",
              "object_tag": "legal_business_name_17243976404907880",
              "object_type": "response",
              "object_attribute": "answer"
            },
            "data_object_type": "engagement",
            "data_object_status": "active-status",
            "data_object_reference": "engagement",
            "dynamic_group_role_mapping": {
              "Third Party": [
                "Supplier Role"
              ]
            },
            "sharable_groups_in_hierarchy": [
              "Third Party"
            ]
          }
        }
        ```
        

### Use data_object_reference fact  to fetch data from linked Object

1. To fetch latest value from object dynamically through rules, use data_object_reference. This will fetch the latest value from object during the time of rule evaluation .
2. Example Snippet:
    
    ```json
    {
      "name": "save_response",
      "order": 2,
      "params": {
        "tag": "supplier_type",
        "attr": "answer",
        "value": {
          "type": "data_object_reference",
          "value": "entity",
          "data_attribute": "supplier_type"
        }
      }
    }
    ```
    

### Use data_object_mapping to fetch data from :

1. Fields can be automatically synced using the data_object_mapping in field configuration. This will fetch data at the time of workflow creation only. If the value at object has been update after workflow creation, the value in the field will not get updated with this method.
2. Example Snippet
    
    ```json
    {
      "tag": "legal_business_name_17243976404907880",
      "body": "Legal Business Name",
      "size": 3,
      "extra": {
        "data_object_mapping": "entity.legal_business_name"
      },
      "disabled": false,
      "field_type": "data_object_mapping",
      "is_required": true,
      "is_filterable": true,
      "workflow_mapping": "name",
      "required_on_step_submit": false
    }
    ```
    

## New Product Enhancements

Review all the new enhancements in product in `#product-announcements` channel and implement that are applicable for your clients. Some can be by default for all clients like:

1. New OS3 Archival Feature Flag: `USE_OS3_ARCHIVAL`
    1. [OS3 Archival and Discard - **Guide**](https://www.notion.so/OS3-Archival-and-Discard-Guide-2b023941d69980f9a900e297e8e7d1d8?pvs=21) 
2. Disable Completed Workflows: `DISABLE_COMPLETED_WORKFLOWS`
    1.  https://vetted.slack.com/archives/CRGQ1AA23/p1763630091804439
3. Alternate for Child Workflows: 
    1. [Child workflow alternative for related processes](https://www.notion.so/Child-workflow-alternative-for-related-processes-2a323941d699803cab04dd3c530cc2bb?pvs=21) 
4. Unified Screening and Monitoring
    1. [Unified Screening & Monitoring Enablement Guide](https://www.notion.so/Unified-Screening-Monitoring-Enablement-Guide-2f523941d69980ee82dbc0ee9533c3f3?pvs=21) 

## Handling scenarios for Disable Completed Workflow Feature(WIP)

Engg has restricted any CTA’s on workflows that are mapped with Completed Kind status. Means no actions can be taken on these workflows, but there are scenarios where Client integrate with ERPs o

## No Hacks in the implementations

1. No use of Admin Only steps  or any additional step added in the config that is not user facing and is being used to carry out some internal actions. `Internal` step type is already disabled by engg. Reach out to `@eca_cust_team`  if there is any use case and you are considering to use admin only steps
    1. Impacts: 
        1. Progress Map will never be 100%
        2. Not sure when engg add the restrictions for certain use cases
2. Use of intermediate fields (not visible to Clients): if there is ever a scenario where you may have to intermediate fields due to any reasons, please check `@eca_cust_team`  first and explain the use case. If there no solution after discussion, we have to check with engg about the enhancements
    1. Intermediate Fields are:
        1. any field with an attribute `“hidden”: true`  
        2. field with an attribute `“is_enabled”: false`  and rule to enable this field and update `“is_enabled”` flag to true

## Feedback/Additional Best Practices

<aside>
💡

Add your feedback or any additional best practices you followed for you projects

</aside>

| Feature/Area of the Config | Best Practice Followed | Contributor Name | Client Name | Reference Link |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
|  |  |  |  |  |