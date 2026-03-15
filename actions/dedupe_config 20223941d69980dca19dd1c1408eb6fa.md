# dedupe_config

Description: JSON object to determine which fields to use for elimination of duplicates
Mandatory?: No
Type: object

- This is optional, key should not be defined if no de-duplication config is required.
- It is key value pair where `required` key is mandatory if `dedupe_config` is defined.
- `required` key’s value must be a list of string and list should contain at least one element.
- All the strings inside the list should be a key in `request_data_mapping` for each object in `related_workflow_mapping` except `name` and `provider`. These are special scenarios.
- `dedupe_against_parent_object` can be used if the screening action is performed on a workflow that was created from an object that contains the screening tab. This will allow duplicate check for existing screening data found on the object.
- `parent_object_reference` - object reference used to identify the correct parent object as defined in the object schema. Mandatory if `dedupe_against_parent_object` is `true`
- Value looks something like:

```json
{
	"required": ["key1", "key2",...] // required
	"dedupe_against_parent_object": false, // optional 
	"parent_object_reference": <object_ref> // optional
}
```