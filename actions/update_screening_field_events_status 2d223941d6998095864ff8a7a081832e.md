# update_screening_field_events_status

Allowed on events: all
Available in Studio JSON editor: Yes
Deprecated?: No
Event Generated: no event generated
Sync or Async: async

# Description

## Allowed on events

## Params

[Parameters](Parameters%202d223941d6998027beecf6a2ee8bba7e.csv)

## Associated error codes

## Caveats

# Examples

# Overview

This action updates the status of screening events based on request IDs from a screening field. It allows bulk status updates with flexible filtering options.

## Action Name

`update_screening_field_events_status`

## Use Cases

- Move screening events from `NOT_REVIEWED` to `IN_REVIEW` when a reviewer starts working
- Clear events to `CLEARED` status after review is complete
- Bulk update events with specific filters (object types, statuses, event types)

## Configuration

### Basic Example

```json
{
  "name": "update_screening_field_events_status",
  "params": {
    "tag": "screening_field_tag",
    "target_status": "IN_REVIEW"
  }
}

```

### Full Example with Filters

```json
{
  "name": "update_screening_field_events_status",
  "params": {
    "tag": "screening_field_tag",
    "target_status": "CLEARED",
    "event_filters": {
      "object_types": {"type": "value", "value": ["searchrequest", "screeningentity"]},
      "statuses": {"type": "value", "value": ["NOT_REVIEWED", "IN_REVIEW"]},
      "event_types": {"type": "value", "value": ["NEW_ALERT", "ALERT_UPDATE"]},
      "status_changed_by_workflow_id": {"type": "attribute", "object_type": "workflow", "object_attribute": "id"}
    }
  }
}

```

## Parameters

### Required Parameters

| Parameter | Type | Description | Example |
| --- | --- | --- | --- |
| `tag` | string | Tag of the screening field containing request_ids | `"screening_field"` |
| `target_status` | string | Status to set on matching events | `"IN_REVIEW"`, `"CLEARED"`, `"NOT_REVIEWED"` |

### Optional Parameters

| Parameter | Type | Description | Example |
| --- | --- | --- | --- |
| `event_filters` | object | Filters to select which events to update | See below |

### Event Filters (all optional, all support fact expressions)

| Filter | Type | Description | Example |
| --- | --- | --- | --- |
| `object_types` | list[string] | Filter by object types | `["searchrequest", "screeningentity", "screeningalert"]` |
| `statuses` | list[string] | Filter by current event statuses | `["NOT_REVIEWED", "IN_REVIEW"]` |
| `event_types` | list[string] | Filter by event types | `["NEW_ALERT", "ALERT_UPDATE"]` |
| `status_changed_by_workflow_id` | integer | Filter by workflow that last changed the status | `123` (workflow ID) |

## How It Works

1. **Retrieves request_ids** from the screening field's answer
2. **Finds all screening events** associated with those request IDs
3. **Applies filters** (if provided) to narrow down which events to update
4. **Updates matching events**:
    - Sets `status` to `target_status`
    - Sets `status_changed_by_workflow_id` to current workflow ID
5. **Triggers provider logic** if target status is `CLEARED`

## Important Behaviors

### Implicit Filters (Always Applied)

- `via_search_request = true` - Events are fetched via search request relationships
- `event_time` - Filtered by workflow creation date

### status_changed_by_workflow_id Behavior

- **As a filter**: If provided in `event_filters`, only updates events where `status_changed_by_workflow_id` matches
- **As a value**: Always sets to **current workflow ID** (the workflow performing the update)

### Example Scenario

```json
{
  "event_filters": {
    "status_changed_by_workflow_id": {"type": "value", "value": 100}
  }
}

```

- **Filters**: Only updates events where `status_changed_by_workflow_id = 100`
- **Updates**: Sets `status_changed_by_workflow_id = current_workflow.id` (e.g., 200)

## Common Patterns

### Pattern 1: Move All Events to In Review

```json
{
  "name": "update_screening_field_events_status",
  "params": {
    "tag": "screening_field",
    "target_status": "IN_REVIEW"
  }
}

```

**Effect**: Updates ALL events for the request IDs to `IN_REVIEW`

### Pattern 2: Clear Only NOT_REVIEWED Events

```json
{
  "name": "update_screening_field_events_status",
  "params": {
    "tag": "screening_field",
    "target_status": "CLEARED",
    "event_filters": {
      "statuses": {"type": "value", "value": ["NOT_REVIEWED"]}
    }
  }
}

```

**Effect**: Only clears events that are currently `NOT_REVIEWED`

### Pattern 3: Update Only SearchRequest Events

```json
{
  "name": "update_screening_field_events_status",
  "params": {
    "tag": "screening_field",
    "target_status": "IN_REVIEW",
    "event_filters": {
      "object_types": {"type": "value", "value": ["searchrequest"]}
    }
  }
}

```

**Effect**: Only updates events for SearchRequest objects, not entities or alerts

### Pattern 4: Clear Events Modified by Specific Workflow

```json
{
  "name": "update_screening_field_events_status",
  "params": {
    "tag": "screening_field",
    "target_status": "CLEARED",
    "event_filters": {
      "status_changed_by_workflow_id": {
        "type": "attribute",
        "object_type": "workflow",
        "object_attribute": "id"
      }
    }
  }
}

```

**Effect**: Only clears events that were last modified by the current workflow

## Valid Status Values

- `NOT_REVIEWED` - Event has not been reviewed
- `IN_REVIEW` - Event is currently being reviewed
- `CLEARED` - Event has been cleared/resolved

## Notes

- If no request_ids are found in the screening field, the action skips silently
- All event_filters support fact expressions for dynamic values
- When target_status is `CLEARED`, provider-specific logic is triggered
- The action processes all object types in parallel for efficiency

## Troubleshooting

### No Events Updated

**Check**:

1. Does the screening field have request_ids in its answer?
2. Do the filters match any events?
3. Are the events within the workflow's creation date range?

### Wrong Events Updated

**Check**:

1. Review your `event_filters` - they might be too broad or too narrow
2. Check if `status_changed_by_workflow_id` filter is needed
3. Verify `object_types` filter includes the correct types

## Related Actions

- `set_screening_update_event_status` - Updates events based on screening_update_events field (not screening field)

# Update Screening Field Events Status Action

## Overview

This action updates the status of screening events based on request IDs from a screening field. It allows bulk status updates with flexible filtering options.

## Action Name

`update_screening_field_events_status`

## Use Cases

- Move screening events from `NOT_REVIEWED` to `IN_REVIEW` when a reviewer starts working
- Clear events to `CLEARED` status after review is complete
- Bulk update events with specific filters (object types, statuses, event types)

## Configuration

### Basic Example

```json
{
  "name": "update_screening_field_events_status",
  "params": {
    "tag": "screening_field_tag",
    "target_status": "IN_REVIEW"
  }
}

```

### Full Example with Filters

```json
{
  "name": "update_screening_field_events_status",
  "params": {
    "tag": "screening_field_tag",
    "target_status": "CLEARED",
    "event_filters": {
      "object_types": {"type": "value", "value": ["searchrequest", "screeningentity"]},
      "statuses": {"type": "value", "value": ["NOT_REVIEWED", "IN_REVIEW"]},
      "event_types": {"type": "value", "value": ["NEW_ALERT", "ALERT_UPDATE"]},
      "status_changed_by_workflow_id": {"type": "attribute", "object_type": "workflow", "object_attribute": "id"}
    }
  }
}

```

## Parameters

### Required Parameters

| Parameter | Type | Description | Example |
| --- | --- | --- | --- |
| `tag` | string | Tag of the screening field containing request_ids | `"screening_field"` |
| `target_status` | string | Status to set on matching events | `"IN_REVIEW"`, `"CLEARED"`, `"NOT_REVIEWED"` |

### Optional Parameters

| Parameter | Type | Description | Example |
| --- | --- | --- | --- |
| `event_filters` | object | Filters to select which events to update | See below |

### Event Filters (all optional, all support fact expressions)

| Filter | Type | Description | Example |
| --- | --- | --- | --- |
| `object_types` | list[string] | Filter by object types | `["searchrequest", "screeningentity", "screeningalert"]` |
| `statuses` | list[string] | Filter by current event statuses | `["NOT_REVIEWED", "IN_REVIEW"]` |
| `event_types` | list[string] | Filter by event types | `["NEW_ALERT", "ALERT_UPDATE"]` |
| `status_changed_by_workflow_id` | integer | Filter by workflow that last changed the status | `123` (workflow ID) |

## How It Works

1. **Retrieves request_ids** from the screening field's answer
2. **Finds all screening events** associated with those request IDs
3. **Applies filters** (if provided) to narrow down which events to update
4. **Updates matching events**:
    - Sets `status` to `target_status`
    - Sets `status_changed_by_workflow_id` to current workflow ID
5. **Triggers provider logic** if target status is `CLEARED`

## Important Behaviors

### Implicit Filters (Always Applied)

- `via_search_request = true` - Events are fetched via search request relationships
- `event_time` - Filtered by workflow creation date

### status_changed_by_workflow_id Behavior

- **As a filter**: If provided in `event_filters`, only updates events where `status_changed_by_workflow_id` matches
- **As a value**: Always sets to **current workflow ID** (the workflow performing the update)

### Example Scenario

```json
{
  "event_filters": {
    "status_changed_by_workflow_id": {"type": "value", "value": 100}
  }
}

```

- **Filters**: Only updates events where `status_changed_by_workflow_id = 100`
- **Updates**: Sets `status_changed_by_workflow_id = current_workflow.id` (e.g., 200)

## Common Patterns

### Pattern 1: Move All Events to In Review

```json
{
  "name": "update_screening_field_events_status",
  "params": {
    "tag": "screening_field",
    "target_status": "IN_REVIEW"
  }
}

```

**Effect**: Updates ALL events for the request IDs to `IN_REVIEW`

### Pattern 2: Clear Only NOT_REVIEWED Events

```json
{
  "name": "update_screening_field_events_status",
  "params": {
    "tag": "screening_field",
    "target_status": "CLEARED",
    "event_filters": {
      "statuses": {"type": "value", "value": ["NOT_REVIEWED"]}
    }
  }
}

```

**Effect**: Only clears events that are currently `NOT_REVIEWED`

### Pattern 3: Update Only SearchRequest Events

```json
{
  "name": "update_screening_field_events_status",
  "params": {
    "tag": "screening_field",
    "target_status": "IN_REVIEW",
    "event_filters": {
      "object_types": {"type": "value", "value": ["searchrequest"]}
    }
  }
}

```

**Effect**: Only updates events for SearchRequest objects, not entities or alerts

### Pattern 4: Clear Events Modified by Specific Workflow

```json
{
  "name": "update_screening_field_events_status",
  "params": {
    "tag": "screening_field",
    "target_status": "CLEARED",
    "event_filters": {
      "status_changed_by_workflow_id": {
        "type": "attribute",
        "object_type": "workflow",
        "object_attribute": "id"
      }
    }
  }
}

```

**Effect**: Only clears events that were last modified by the current workflow

## Valid Status Values

- `NOT_REVIEWED` - Event has not been reviewed
- `IN_REVIEW` - Event is currently being reviewed
- `CLEARED` - Event has been cleared/resolved

## Notes

- If no request_ids are found in the screening field, the action skips silently
- All event_filters support fact expressions for dynamic values
- When target_status is `CLEARED`, provider-specific logic is triggered
- The action processes all object types in parallel for efficiency

## Troubleshooting

### No Events Updated

**Check**:

1. Does the screening field have request_ids in its answer?
2. Do the filters match any events?
3. Are the events within the workflow's creation date range?

### Wrong Events Updated

**Check**:

1. Review your `event_filters` - they might be too broad or too narrow
2. Check if `status_changed_by_workflow_id` filter is needed
3. Verify `object_types` filter includes the correct types

## Related Actions

- `set_screening_update_event_status` - Updates events based on screening_update_events field (not screening field)