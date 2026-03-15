# rel_paths_status_map

Mandatory?: No
Type: JSON

A key-Value map to link the related object with respective tag

```json
{
	"related_path_1.related_path_2": "status-tag"
}
// Beginning with the reference object, it will obtain related_path_1, then from related_path_1, it will gather the objects of related_path_2 and update their status
```