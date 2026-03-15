# Flow structure not drag-drop

Complexity: High
Feedback Type: UI change
Severity: Medium
Status: Rejected

### Flow Structure Not Drag-and-Drop

**Issue**

Flow steps cannot be reordered visually.

**Why this is a problem**

Users must delete and recreate steps to change order, slowing iteration and discouraging experimentation.

**Desired Improvement**

Enable drag-and-drop reordering of steps within a flow.

Throw errors if steps are moved further upstream than steps they are dependent on.