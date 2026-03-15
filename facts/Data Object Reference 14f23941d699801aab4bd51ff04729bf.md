# Data Object Reference

Description: This is used to extract details from a data object reference. This is used when SDO data objects are involved.
Shorthand Support: No
Type: data_object_reference

# Syntax

This fact type is used to access data object information from a workflow. Structurally it has three attributes:

- `type` , value for this should be `data_object_reference` always
- `value`
    - This is required
    - Value for this is data object reference
- `data_attribute`
    - This is optional
    - Value for this is property defined on data object.
- `relation_path`
    - This is optional
    - This is a text value.
    - Value for this is path from one object to another defined using `.` (dot) separation.
        - For instance if we want to find head of the department of an employee from an employee object. Then it would look something like this `department.head`
    - Note: Currently referring to an many-to-many relationship will result in computation error during runtime.

```json
{
    "type": "data_object_reference",
    "value": "<data_object_reference>",  // such as entity, engagement, address, etc.,
    "data_attribute": "<optional>",
    "relation_path": "<optional>" // dot separated path to related objects such as department.head
}
```

# Validations

No custom validations.

# Examples

- Extract object id from data object where reference is `entity`
    
    ```json
    {
        "type": "data_object_reference",
        "value": "entity"
    }
    ```
    
- Extract object property `name` from data object where reference is `entity`
    
    ```json
    {
        "type": "data_object_reference",
        "value": "entity",
        "data_attribute": "name"
    }
    ```
    
- Extract name of the head of the department from an employee object
    
    <aside>
    🚨
    
    Here schema for employee and department should be defined, where head (an employee) is a one-to-one relationship with department and there is a one-to-one relationship between employee and department.
    
    Here `employee` is a reference in workflow, and `department` & `head` are relationship defined on object schemas.
    
    </aside>
    
    ```json
    {
        "type": "data_object_reference",
        "value": "employee",
        "relation_path": "department.head"
        "data_attribute": "name"
    }
    ```