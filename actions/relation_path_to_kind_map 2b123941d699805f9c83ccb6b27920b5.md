# relation_path_to_kind_map

Description: A mapping of relation paths ("self" or foreign-key/property relationships) to lists of workflow kind tags.
For each path, specifies which workflow kinds should be considered for status updates.
Mandatory?: Yes
Type: dictionary

# Description

A mapping of relation paths ("self" or foreign-key/property relationships) to lists of workflow kind tags.
For each path, specifies which workflow kinds should be considered for status updates.

## Additional Validation

- kind tags provided here must also be present in `kind_to_status_map`

## Usage Notes

- Use `self` for denoting workflows related to the object that is referenced by `root_object_reference`

# Example

```json
{
    "self": ["engagement", "address"],
    "engagements": ["recertification"]
}
```