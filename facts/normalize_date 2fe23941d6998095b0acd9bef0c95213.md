# normalize_date

Allowed Options: output_format
Description: This can be used to normalize a string value representing a date into a standard format
Operation Type: date

# Description

This can be used to normalize a string value representing a date into a standard format

# Validation

- only 1 variable can be passed for this formulae since it normalizes and returns a single answer
- `output_format`  is the output date format of the string
    - Validation for this will be added later on

# Sample Config

### 1) Normalize a **hardcoded year** (int) → `"YYYY-01-01"`

```json
{
  "type": "formulae",
  "operation": "normalize_date",
  "variables": [{ "type": "value", "value": 2022 }],
  "options": {}
}
```

**Expected:** `"2022-01-01"`

---

### 2) Normalize **Day-Month-Year string** → `"YYYY-MM-DD"`

```json
{
  "type": "formulae",
  "operation": "normalize_date",
  "variables": [{ "type": "value", "value": "4-Feb-2022" }],
  "options": {}
}
```

**Expected:** `"2022-02-04"` 

---

### 3) Normalize **Month-Year string** → `"YYYY-MM-01"`

```json
{
  "type": "formulae",
  "operation": "normalize_date",
  "variables": [{ "type": "value", "value": "Feb-2022" }],
  "options": {}
}
```

**Expected:** `"2022-02-01"` 

---

### 4) Normalize **a step attribute** (example: step completed_at)

```json
{
  "type": "formulae",
  "operation": "normalize_date",
  "variables": [
    {
      "type": "attribute",
      "object_type": "step",
      "object_tag": "step_0",
      "object_attribute": "completed_at"
    }
  ],
  "options": {}
}
```

**Expected:** normalized date string based on that value.

---

### 5) Normalize with an explicit output format (optional option)

If you support an option like `output_format`:

```json
{
  "type": "formulae",
  "operation": "normalize_date",
  "variables": [{ "type": "value", "value": "4-Feb-2022" }],
  "options": { "output_format": "%Y-%m-%d" }
}
```