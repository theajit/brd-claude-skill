# Flow name / flow tag ambiguous

Assigned to: Aman Saxena
Complexity: Low
Feedback Type: UI change
Severity: Medium
Sprint: 191
Status: Done

### Flow Name / Flow Tag Ambiguous

**Issue**

- Flow creation modal asks for a unique “tag,” but placeholder text reads `my_flow_name`, which is misleading.
    
    ![Screenshot 2026-01-21 at 6.41.07 PM.png](Screenshot_2026-01-21_at_6.41.07_PM.png)
    
- Validation rules (auto-underscore on spaces, hyphens disallowed) are enforced but not clearly communicated.
- Flows are initially created as `UNTITLED-FLOW`, with renaming deferred.

**Why this is a problem**

- Users are unsure how flows are identified versus referenced programmatically, leading to inconsistent naming and misuse.
- If newly created flow is `UNTITLED-FLOW` by default, it is difficult to find the one you have just created in the list with a bunch of other untitled flows.

**Desired Improvement**

- Update placeholder copy from `my_flow_name` to `my_flow_tag`.
- Retain existing validation rules, but ensure they are clear and intentional.
- Prompt users for both **Flow Name** and **Flow Tag** at creation.
    - Allow `UNTITLED-FLOW` as the default name if left blank.

![image.png](image.png)