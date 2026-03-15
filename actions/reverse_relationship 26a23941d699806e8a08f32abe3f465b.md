# reverse_relationship

Mandatory?: No
Type: boolean

This parameter defaults to False when not provided in action config. 

- When set to false, this suggests that `relation_name` provided in action config is present in object type schema of data object returned by `object` schema.
- When set to true, this suggests that `relation_name` provided in action config is present in object type schema of data objects returned by `to_link_objects` parameter.