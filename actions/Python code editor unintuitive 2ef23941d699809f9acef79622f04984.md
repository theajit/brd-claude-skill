# Python code editor unintuitive

Complexity: Low
Feedback Type: UI change
Severity: Low
Sprint: 192
Status: In progress

### Python Code Editor Unintuitive

**Issue**

The Python code editor is blank and provides no guidance.

**Why this is a problem**

Users do not know expected inputs, outputs, or structure, increasing development time and fear of errors.

**Desired Improvement**

Provide skeletal or template Python code to guide users. Similar to this template code.

Also insert a help text that says **“No return statements. Simply assign required result to result variable.”**

```python
# Access input data
message = input.get('message', 'default')

# Access previous step output
api_response = steps.get('fetch_data', {})
status = api_response.get('status')

# Access workflow context
flow_id = context.get('flow_id')
step_count = len(context.get('steps', {}))

# Set the result
result = {
    'message': message,
    'api_status': status,
    'flow_id': flow_id,
    'step_count': step_count
}
```