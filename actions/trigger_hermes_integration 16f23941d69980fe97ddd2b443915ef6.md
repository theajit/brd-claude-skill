# trigger_hermes_integration

Allowed on events: all
Available in Studio: Yes
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: async

# Description

This action has following parameters:

- `tag`
    - string / text
    - required
    - It should be a valid field tag and referred field should be of type `integration`
- `input_data`
    - key-value pair where key is a string / text and value is a fact expression
- `pipeline_tag`
    - required

# **Hermes Integration Action**

The Hermes Integration Action allows you to trigger asynchronous integrations through the Hermes service.

## **Action Configuration**

```json
{
  "name": "trigger_hermes_integration",
  "params": {
    "tag": "integration_field_tag",
    "input_data": {  // Optional
      "key1": {"type": "value", "value": "test"},
      "key2": {
        "type": "attribute",
        "object_type": "field",
        "object_tag": "field-tag",
        "object_attribute": "answer"
      }
    },
    "pipeline_tag": "hermes_pipeline_tag"
  }
}
```

### **Parameters**

- tag (required): The field tag of the integration field where the action will be performed
- input_data (optional): A dictionary mapping keys to values that will be sent as payload to the Hermes service
- pipeline_tag (required): The flow tag which will be used to trigger the hermes pipeline.

### **Integration Field Configuration**

The integration field must be configured with:

```json
{
  "field_type": "integration",
  "extra": {
	  "hermes": true
  }
}
```

- hermes: Required. Specifies the field to use hermes for integration.

## **Response Format**

The action will store the integration results in the field's integration_json with the following structure:

```json
{
  "status_code": "success|error",
  "status_message": "Message describing the result",
  "auto_generated_id": "uuid-string",  // Saved for successful integrations
  // ... additional response data from Hermes
}
```

## **Error Handling**

The action will validate:

- The field tag exists and is an integration field
- The api_type is not defined for the integration field
- The interface_tag is not defined for the integration field

Common error scenarios:

- Invalid field tag
- Invalid api_type in field definition (Should not be present)
- Invalid interface_tag type (Should not be present)
- Integration service errors (captured in response)

## **Example**

Field Configuration

```json
{
  "tag": "vendor_lookup",
  "field_type": "integration",
  "extra": {
    "hermes": true,
  },
  "required": false,
  "is_visible": false
}
```

Corresponding Action Configuration

```json
{
  "name": "trigger_hermes_integration",
  "params": {
    "tag": "vendor_lookup",
    "input_data": {
      "vendor_id": {
        "type": "attribute",
        "object_type": "response",
        "object_tag": "vendor_id_field_tag",
        "object_attribute": "answer"
      },
      "search_filters": {
        "type": "attribute",
        "object_type": "response",
        "object_tag": "search_filters_field_tag",
        "object_attribute": "answer"
      },
      "include_inactive": {
        "type": "value",
        "value": true
      }
    },
    "pipeline_tag": "hermes_pipeline_tag"
  }
}
```

## Allowed on events

All

## Associated error codes

NA

## Saving Data Back to the Integration Field

**What this section does:** After your pipeline processes data from an external provider, it needs to send the results back to the system so they can be stored in your workflow. Think of this as the "return trip" where processed information comes back home.

**Important:** Make sure you've already set up your Krypton Connection before following these steps.

### Step-by-Step Guide

**Step 1: Add the final step to your pipeline**

- In the pipeline editor, add a new HTTP step at the very end (after all other processing steps)
- This step acts as the messenger that delivers your processed data back to the system

**Step 2: Choose your connection**

- From the connection dropdown menu, select your Krypton connection
- This will add the required authentication details required for the API call.

**Step 3: Set the request type**

- Select **POST** as the method type
- This is the standard way to send data back to the system

**Step 4: Set the destination address**

- In the URL field, enter:
    
    `{{trigger_data.body.krypton_extra_data.base_callback_url}}/api/v1/integrations/hermes/response/`
    
- This address tells the system exactly where to deliver your data

**Step 5: Configure the headers**

- Headers are like address labels on an envelope. Add these two:
    - **X-DTS-SCHEMA**: Use the dynamic value `{{trigger_data.body.krypton_extra_data.schema_name}}`
    - **Content-Type**: Set this to `application/json`

**Step 6: Prepare your data package**

- You'll need to include the following information in your payload:
    - **field_tag**: Which field should receive this data (use `{{trigger_data.body.integration_field_tag}}`)
    - **workflow_id**: Which workflow this belongs to (use `{{trigger_data.body.workflow_id}}`)
    - **payload**: The complete data package to save (use the processed output from your pipeline)
    - **krypton__integration_rows(optional)**: The specific data rows that should appear in the integration results(read only table).

> **Tip:** All data processing and formatting must happen *before* this final step. By the time you reach this step, your data should be ready to save as-is.
> 

### JSON Template

If you need the complete JSON configuration for this step, here's the template format for the last step:

```json
"http_send_http_request_1": {
	  "id": "http_send_http_request_1",
	  "type": "PIECE",
	  "name": "Send Integration Data to Krypton",
	  "logo_url": "[https://cdn.activepieces.com/pieces/http.png](https://cdn.activepieces.com/pieces/http.png)",
	  "settings": {
	      "piece": {
	          "name": "http",
	          "namespace": "core",
	          "version": "1.0.1"
	      },
	      "action": "send_request",
	      "input": {
	          "method": "POST",
	          "url": "{{trigger_data.body.krypton_extra_data.base_callback_url/api/v1/integrations/hermes/response/}}",
	          "headers": {
	              "X-DTS-SCHEMA": "{{trigger_data.body.krypton_extra_data.schema_name}}",
	              "Content-Type": "application/json"
	          },
	          "query_params": null,
	          "body": {
	              "field_tag": "{{trigger_data.body.integration_field_tag}}",
	              "workflow_id": "{{trigger_data.body.workflow_id}}",
	              "payload": "{{steps.http_send_http_request.output.body}}",
	              "krypton__integration_rows": "{{steps.http_send_http_request.output.body}}"
	          },
	          "form_data": null,
	          "files": [],
	          "authentication": null,
	          "ignore_ssl": true,
	          "timeout": 30
	      },
	      "error_handling": {
	          "continue_on_failure": false,
	          "retry_on_failure": true,
	          "max_attempts": 3,
	          "failure_condition": []
	      },
	      "connection_key": "68ac481d19915636080c6704"
	  },
	  "next_action_id": null
	}
```

Payload structure:

```json
{
  "field_tag": "{{trigger_data.body.integration_field_tag}}",
  "workflow_id": "{{trigger_data.body.workflow_id}}",
  "payload": "{{steps.http_send_http_request.output.body}}",
  "krypton__integration_rows": "{{steps.http_send_http_request.output.body}}"
}
```

## Feedback on Hermes Integration Action

[Hermes Integration Feedback](Hermes%20Integration%20Feedback%203bde0dcedeb8414f8bd9df8821a47e25.csv)

# References

[Hermes UI Onboarding Doc](https://www.notion.so/Hermes-UI-Onboarding-Doc-24823941d6998067a192f2b2b46be6f6?pvs=21)