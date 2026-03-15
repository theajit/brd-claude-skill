# data_object_reference_to_objects

Mandatory?: Yes
Type: object

This attribute is used to copy data object reference from existing workflow to newly created workflow. This is a key-value pair where key is data object reference to be created in new workflow and value is a data object reference fact.

### Example

```jsx
{
    "data_object_reference_to_objects": {
        "linked_entity": {
            "type": "data_object_reference",
            "value": "entity"
        },
        "linked_engagement": {
            "type": "data_object_reference",
            "value": "engagement"
        }
    }
}
```