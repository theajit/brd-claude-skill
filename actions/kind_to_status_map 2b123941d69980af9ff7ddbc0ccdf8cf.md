# kind_to_status_map

Description: Maps workflow kind tags to the target status tags. Specifies which workflows (by kind) should be updated
and to what status.
Mandatory?: Yes
Type: dictionary

# Description

Maps workflow kind tags to the target status tags. Specifies which workflows (by kind) should be updated and to what status.

## Caveat

Existence check for kinds and statuses are not done during validation.

Reasons:

- It can create dependencies between kinds
- The current kind may not even be created at this moment

<aside>
❗

Run-time error will be thrown in case of invalid maping

</aside>

# Example

`{"engagement": "cancelled", "bank": "inactive"}`