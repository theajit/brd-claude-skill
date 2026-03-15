# Screening Data Extraction Fact

Description: Used to extract and aggregate field in screening matches against multiple search requests
Shorthand Support: No

# 

## Overview

The `screening_extraction` fact allows you to extract and collect data from screening entities (like companies, individuals, or organizations) that were found during a screening search. This is useful when you need to work with specific information from screening results in your workflow rules.

## Basic Concept

When you perform a screening search (e.g., checking if a supplier appears on sanctions lists), the system stores detailed information about each match. The screening extraction fact lets you:

1. Pull out specific pieces of information from those matches
2. Filter which matches you want to look at
3. Collect the extracted data into a list

## Simple Example

Let's say you screened a supplier and found 3 potential matches. Each match has information like:

- Company name
- Country
- Risk level
- Match confidence score

You want to extract just the company names from matches that are high risk. The screening extraction fact does exactly that!

## Configuration

### Basic Structure

```json
{
  "type": "screening_extraction",
  "screening_field_tag": "supplier_screening",
  "jmespath": "label",
  "filters": [],
  "flatten": false
}

```

### Required Fields

| Field | Description | Example |
| --- | --- | --- |
| `type` | Always `"screening_extraction"` | `"screening_extraction"` |
| `screening_field_tag` | The tag of your screening field | `"supplier_screening"` |
| `jmespath` | What data to extract (see below) | `"label"` or `"countries[0]"` |

### Optional Fields

| Field | Description | Example |
| --- | --- | --- |
| `filters` | List of conditions to filter matches | See "Filtering" section below |
| `flatten` | Boolean to determine if output should be flattened |  |

## Extracting Data with JMESPath

JMESPath is a simple query language for JSON. Think of it as a way to point to the data you want.

### Common Examples

| What You Want | JMESPath | Result |
| --- | --- | --- |
| Company name | `"label"` | `"ACME Corporation"` |
| First country | `"countries[0]"` | `"USA"` |
| All countries | `"countries"` | `["USA", "CAN"]` |
| Risk score | `"final_score"` | `0.95` |
| All risk types | `"risks"` | `["sanctions", "pep"]` |
|  |  |  |

### Real Example

If your screening data looks like this: 

```json
{
  "label": "ACME Corporation",
  "countries": ["USA", "CAN"],
  "final_score": 0.95
}

```

- `jmespath: "label"` → Returns: `"ACME Corporation"`
- `jmespath: "countries[0]"` → Returns: `"USA"`
- `jmespath: "final_score"` → Returns: `0.95`

## Filtering Matches

Filters let you select which screening matches to extract data from. You can filter by various fields.

### Filter Structure

Each filter has three parts:

```json
{
  "field": "status",
  "operator": "eq",
  "value": {"type": "value", "value": "PENDING"} #FactExpression
}

```

### Available Filter Fields

### Direct Adjudication Fields

| Field | Description | Example Values |
| --- | --- | --- |
| `status` | Review status | `"PENDING"`, `"APPROVED"`, `"REJECTED"` |
| `risk_level` | Risk classification | `"HIGH"`, `"MEDIUM"`, `"LOW"` |
| `entity_match_strength` | How confident the match is | `0.95` (0 to 1) |

### Screening Entity Fields (use `screening_entity__` prefix)

| Field | Description | Example Values |
| --- | --- | --- |
| `screening_entity__provider` | Screening data source | `"SAYARI_V2"`, `"DOW_JONES_V2"` |
| `screening_entity__entity_type` | Type of entity | `"ORGANIZATION"`, `"PERSON"` |
| `screening_entity__priority_score` | Entity priority score | `0.85` (0 to 1) |

### Adjudication Option Fields (use `selected_option__` prefix)

| Field | Description | Example Values |
| --- | --- | --- |
| `selected_option__name` | Option selected by reviewer | `"match"`, `"true_match"`, `"no_match"` |
| `selected_option__adjudication_decision` | Decision type | `"Match"`, `"No Match"`, `"More Info Required"` |

### Filter Operators

| Operator | Description | Works With | Example |
| --- | --- | --- | --- |
| `eq` | Equals (exact match) | Any field | `{"field": "status", "operator": "eq", "value": "PENDING"}` |
| `contains` | Contains (substring) | Text fields | `{"field": "screening_entity__provider", "operator": "contains", "value": "SAYARI"}` |
| `not_contains` | Does not contain | Text fields | `{"field": "selected_option__name", "operator": "not_contains", "value": "no_match"}` |
| `less_than` | Less than | Numbers | `{"field": "screening_entity__priority_score", "operator": "less_than", "value": 0.5}` |
| `greater_than` | Greater than | Numbers | `{"field": "screening_entity__priority_score", "operator": "greater_than", "value": 0.8}` |

### List Values

For `eq`, `contains`, and `not_contains`, you can provide a list of values to match any of them:

```json
{
  "field": "selected_option__name",
  "operator": "eq",
  "value": {"type": "value", "value": ["match", "true_match"]}
}

```

This matches if the option name is either "match" OR "true_match".

## Complete Examples

### Example 1: Extract All Company Names

Get names of all companies found in screening:

```json
{
  "type": "screening_extraction",
  "screening_field_tag": "supplier_screening",
  "jmespath": "label"
}

```

**Result:** `["ACME Corporation", "Beta Industries", "Gamma Trading"]`

---

### Example 2: Extract High-Risk Entities Only

Get names of only high-risk matches:

```json
{
  "type": "screening_extraction",
  "screening_field_tag": "supplier_screening",
  "jmespath": "label",
  "filters": [
    {
      "field": "risk_level",
      "operator": "eq",
      "value": {"type": "value", "value": "HIGH"}
    }
  ]
}

```

**Result:** `["ACME Corporation"]`

---

### Example 3: Extract Countries from Approved Matches

Get the first country from each approved match:

```json
{
  "type": "screening_extraction",
  "screening_field_tag": "supplier_screening",
  "jmespath": "countries[0]",
  "filters": [
    {
      "field": "status",
      "operator": "eq",
      "value": {"type": "value", "value": "APPROVED"}
    }
  ]
}

```

**Result:** `["USA", "CHN"]`

---

### Example 4: Multiple Filters (AND Logic)

Get names from SAYARI provider with high priority score:

```json
{
  "type": "screening_extraction",
  "screening_field_tag": "supplier_screening",
  "jmespath": "label",
  "filters": [
    {
      "field": "screening_entity__name",
      "operator": "contains",
      "value": {"type": "value", "value": "abc motors"}
    },
    {
      "field": "screening_entity__priority_score",
      "operator": "greater_than",
      "value": {"type": "value", "value": 0.8}
    }
  ]
}

```

**Result:** `["ACME Corporation"]` (only entities matching BOTH conditions)

---

### Example 5: Exclude Certain Options

Get names excluding "no_match" decisions:

```json
{
  "type": "screening_extraction",
  "screening_field_tag": "supplier_screening",
  "jmespath": "label",
  "filters": [
    {
      "field": "selected_option__name",
      "operator": "not_contains",
      "value": {"type": "value", "value": "no_match"}
    }
  ]
}

```

**Result:** `["ACME Corporation", "Beta Industries"]`

---

### Example 6: Match Multiple Options

Get names where option is either "match" or "true_match":

```json
{
  "type": "screening_extraction",
  "screening_field_tag": "supplier_screening",
  "jmespath": "label",
  "filters": [
    {
      "field": "selected_option__name",
      "operator": "eq",
      "value": {"type": "value", "value": ["match", "true_match"]}
    }
  ]
}

```

**Result:** `["ACME Corporation", "Beta Industries"]`

### Example 7: Combine lists of Risks into one large list

Flatten lists of lists into a single list.

```json
{
  "type": "screening_extraction",
  "screening_field_tag": "supplier_screening",
  "jmespath": "risks",
  "flatten": true
}
```

**Result:** `["sanctions", "adverse_media", "pep"]` 

(instead of `[["sanctions", "adverse_media"], ["pep"]]`) 

## Common Use Cases

### 1. Collect All Sanctioned Entity Names

```json
{
  "type": "screening_extraction",
  "screening_field_tag": "supplier_screening",
  "jmespath": "label",
  "filters": [
    {
      "field": "selected_option__adjudication_decision",
      "operator": "eq",
      "value": {"type": "value", "value": "Match"}
    }
  ]
}

```

### 2. Get Risk Scores Above Threshold

```json
{
  "type": "screening_extraction",
  "screening_field_tag": "supplier_screening",
  "jmespath": "final_score",
  "filters": [
    {
      "field": "screening_entity__priority_score",
      "operator": "greater_than",
      "value": {"type": "value", "value": 0.7}
    }
  ]
}

```

### 3. Extract Countries from Pending Reviews

```json
{
  "type": "screening_extraction",
  "screening_field_tag": "
  ",
  "jmespath": "countries",
  "filters": [
    {
      "field": "status",
      "operator": "eq",
      "value": {"type": "value", "value": "PENDING"}
    }
  ]
}

```

## Important Notes

1. **Active Adjudications Only**: By default, only active screening adjudications are included. Inactive/archived matches are automatically excluded.
2. **Empty Results**: If no matches are found or no data matches your filters, you'll get an empty list `[]`.
3. **Multiple Filters**: When you use multiple filters, ALL conditions must be true (AND logic). There's no OR logic between filters.
4. **Case Sensitivity**: The `contains` and `not_contains` operators are case-insensitive for string matching.
5. **Null Values**: If a field doesn't exist or is null in the screening data, it won't be included in the results.

## Troubleshooting

### I'm getting an empty list `[]`

**Possible reasons:**

- No screening results exist for that field
- Your filters are too restrictive
- The JMESPath doesn't match any data
- All matches are inactive

**Solution:** Try removing filters one by one to see which one is causing the issue.

### I'm getting `COMPUTATION_ERROR`

**Possible reasons:**

- Invalid JMESPath syntax
- The screening field doesn't exist
- Database/system error
- Invalid FactExpression used for Filter Values

**Solution:** Check your JMESPath syntax, verify the screening field tag is correct and check the FactExpression used for the Filter `value`

### The data I want isn't available

**Solution:** Check what fields are available in your screening data. Different screening providers may have different data structures. Use a simple JMESPath like `"@"` to see all available data.

## Summary

The screening extraction fact is a powerful tool for:

- ✅ Extracting specific data from screening results
- ✅ Filtering matches based on various criteria
- ✅ Collecting data into lists for further processing
- ✅ Making decisions based on screening outcomes

Use it whenever you need to work with screening data in your workflow rules!