# field_values_path

Mandatory?: Yes
Type: object

This attribute is used to define how field responses in new workflows should be populated. This attribute is a key-value pair where key is field tag of workflow kind referred by `kind` attribute and value is a `JmesPath` for getting the field value from the integration result.

### Example

```json
{
   "country": "obj.country",
   "state": "obj.state",
   "main_address": "obj.addresses.main"
}
```