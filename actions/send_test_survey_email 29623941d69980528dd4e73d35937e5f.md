# send_test_survey_email

Allowed on events: all
Available in Studio: Yes
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: sync

# Description

## Allowed on events

[Parameters](Parameters%2029623941d69980cd95f2e5434e924758.csv)

## Validations

- `kind_tag` must resolve to a non-empty string
- `recipient_email` must resolve to a non-empty string
- Questionnaire kind must exist in the database
- Questionnaire kind must be marked as `is_questionnaire=True`
- Questionnaire kind must have a default status configured
- `WorkflowKindQuestionnaireConfig` should exist for email field pre-population (optional but recommended)

## Associated error codes

- `COMPUTATION_ERROR`: When kind_tag or recipient_email cannot be resolved
- `TerminateRuleChainPath`: When questionnaire kind is not found or not a questionnaire
- `TerminateRuleChainPath`: When questionnaire kind has no default status configured

## Caveats

- Requires `WorkflowKindQuestionnaireConfig` to be configured for email field pre-population
- Questionnaire kind must exist and be marked as `is_questionnaire=True`
- Creates workflow with name pattern: "Test Survey - {email}"
- Marks created workflow with `created_for_testing = "true"`

# Examples

```json
{
  "name": "send_test_survey_email",
  "params": {
    "kind_tag": {
      "type": "attribute",
      "object_type": "response",
      "object_tag": "questionnaire_kind_field",
      "object_attribute": "answer"
    },
    "recipient_email": {
      "type": "attribute",
      "object_type": "response",
      "object_tag": "test_email_field",
      "object_attribute": "answer"
    }
  }
}

```