# normalize_date_list

Allowed Options: output_format
Description: This can be used to normalize a list of date_string values
Operation Type: date

# Description

This can be used to normalize a LIST OF string value(s) representing a dates into a standard format

read the following first for context

[normalize_date](normalize_date%202fe23941d6998095b0acd9bef0c95213.md)

# Validation

- only 1 variable can be passed for this formulae since it normalizes and returns a single answer (input is list output is list)
- `output_format`  is the output date format of the string
    - Validation for this will be added later on

# Sample Config

### 1) Normalize a **mixed list** → list of `"YYYY-MM-DD"`

Note: per your test, `normalize_date_list` takes **exactly 1 variable**, and that variable must itself be a list.

```json
{
  "type": "formulae",
  "operation": "normalize_date_list",
  "variables": [
    { "type": "value", "value": [2022, "4-Feb-2022", "Feb-2022", 2023, 2024] }
  ],
  "options": {}
}
```

**Expected:**

`["2022-01-01", "2022-02-04", "2022-02-01", "2023-01-01", "2024-01-01"]` 

---

### 2) Normalize a list coming from an attribute (example)

If an attribute returns a list-like value:

```json
{
  "type": "formulae",
  "operation": "normalize_date_list",
  "variables": [
    {
      "type": "attribute",
      "object_type": "field",
      "object_tag": "array_field_tag",
      "object_attribute": "response"
    }
  ],
  "options": {}
}
```

---

### 3) Non-list input → raises `InvalidOperationError`

variables contains a single string (not a list).

```json
{
  "type": "formulae",
  "operation": "normalize_date_list",
  "variables": [{ "type": "value", "value": "2022-01-01" }],
  "options": {}
}
```

**Expected error message:** ``normalize_date_list` requires a list of date values.`

---

### 4) Optional output format (if supported)

```json
{
  "type": "formulae",
  "operation": "normalize_date_list",
  "variables": [{ "type": "value", "value": [2022, "4-Feb-2022", "Feb-2022"] }],
  "options": { "output_format": "%Y-%m-%d" }
}
```