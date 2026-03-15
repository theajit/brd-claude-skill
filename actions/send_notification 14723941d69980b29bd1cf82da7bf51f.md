# send_notification

Allowed on events: all
Available in Studio: Yes
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: async

# Description

- Parameters
    - `template`
        - It is of type `text`
        - It refers to slug of an existing email template.
        - It is mandatory.
    - `to_emails`
        - It is a `fact` type
        - When `fact` is of type `value` , it can be of type text or list of texts. In both cases, value should be valid email.
        - It is mandatory.
    - `cc_emails`
        - It is a `fact` type
        - When `fact` is of type `value` , it can be of type text or list of texts. In both cases, value should be valid email.
        - It is optional.
    - `bcc_emails`
        - It is a `fact` type
        - When `fact` is of type `value` , it can be of type text or list of texts. In both cases, value should be valid email.
        - It is optional
    - `reply_to_email`
        - It is a `fact` type
        - When `fact` is of type `value` . It can be of type text or list of texts. In both cases, value should be valid email.
        - It is optional.
        - Only one of `reply_to_email` or `reply_to_field` should be provided in action configuration.
    - `reply_to_field`
        - It is a `text` type
        - Provided field tag should exist in the workflow definition.
        - Provided field’s type should be `file`.
        - It is optional.
        - Only one of `reply_to_email` or `reply_to_field` should be provided in action configuration.
    - `steps_to_include`
        - It is a `list` type
        - Provided step tags should exist in the workflow definition.
        - It is optional, default is empty list.
    - `data_object_reference`
        
        A string type
        
        Define the data object reference through which object is linked
        
        It provides the object link for referenced object
        
        It is optional
        
    - `language`
        - To define in which language email should be sent
        - If not language provided defaults to `en` (english)
        - It is a `fact` type
- Other validation checks
    - For `template`, provided email template slug should exist in the system.
    - For `to_emails` , `cc_emails`, `bcc_emails` & `reply_to_email` parameters, when `fact` is of type `value` , it can be of type text or list of texts. In both cases,f either value should be valid email or system variable (using notation: `SYS_VAR:variable`)
    - Only one of `reply_to_email` or `reply_to_field` should be provided in action configuration.
        - For `reply_to_field`, provided field tag should exist in the workflow definition and should be of `file` type.
    - For `steps_to_include`, provided step tags should exist in the workflow definition.

## Allowed on events

This action is allowed on all events.

## Associated error codes

[ECA_VAL_1000](https://www.notion.so/ECA_VAL_1000-13d23941d699818cab12f00ef636add1?pvs=21)

[ECA_VAL_1211](https://www.notion.so/ECA_VAL_1211-13d23941d69981d2af11cd9993978b0c?pvs=21)

[ECA_VAL_1212](https://www.notion.so/ECA_VAL_1212-13d23941d699810f86d8db30c87eda7e?pvs=21)

[ECA_VAL_1213](https://www.notion.so/ECA_VAL_1213-13d23941d69981f29e69ead25bcff5bd?pvs=21)

[ECA_VAL_1214](https://www.notion.so/ECA_VAL_1214-13d23941d699815f8925d09c118a36f7?pvs=21)

# Caveats

- For `to_emails`, `cc_emails` or `bcc_emails`, if it is required to concatenate multiple emails from system or environment variables, then structure for value stored against system or environment variables should be in following format: `<email_1>~<email_2>~<email_3>`

# Examples

- Sample 1
    
    ```json
    {
    		"name": "send_notification",
    		"params": {
    				"template": "email_template_slug",
    				"data_object_reference": "data_object_reference_tag" // optional add to get Data Object link
    				"to_emails": {
    						"type": "value",
    						"value": "john.doe@gmail.com"
    				},
    				"cc_emails": {
    						"type": "value",
    						"value": ["john.doe@gmail.com"]
    				},
    				"bcc_emails": {
    						"type": "value",
    						"value": ["john.doe@gmail.com", "jane.doe@gmail.com"]
    				},
    				"reply_to_email": {
    						"type": "value",
    						"value": "hello.world@gmail.com"
    				},
    				"steps_to_include": ["some_step_tag"],
    				"language": {
    						"type": "value",
    						"value": "en"
    				},
    		}
    }
    ```
    
- Sample 2
    
    ```json
    {
    		"name": "send_notification",
    		"params": {
    				"template": "email_template_slug",
    				"to_emails": {
    						"type": "value",
    						"value": "john.doe@gmail.com"
    				},
    				"cc_emails": {
    						"type": "value",
    						"value": ["john.doe@gmail.com"]
    				},
    				"bcc_emails": {
    						"type": "value",
    						"value": ["john.doe@gmail.com", "jane.doe@gmail.com"]
    				},
    				"reply_to_field": "some_file_field_tag",
    				"steps_to_include": ["some_step_tag"]
    		}
    }
    ```