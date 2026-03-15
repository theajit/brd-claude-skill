# aggregation_policy

Mandatory?: Yes
Type: string

This attribute must be one of following values:

- `replace`
    - this replaces existing value in target process
- `join`
    - this joins values from different process using `~`
- `sum`
    - only allowed when `target.attr` is `answer` and output of `source` attribute is number.