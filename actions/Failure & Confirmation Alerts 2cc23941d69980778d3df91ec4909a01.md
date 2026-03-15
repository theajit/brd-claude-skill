# Failure & Confirmation Alerts

Assigned to: Vaibhav Gupta
Complexity: Medium
Environment: Prod
Feedback Type: Missing feature
Reporter: Swathi S
Severity: High
Sprint: 192
Status: In progress
Ticket Link: https://thevetted.atlassian.net/browse/OS3-6908

In the current integration config we have the ability to get the integration failure errors to particular set of persons whenever there is integration failed.
Can we have same ability in Hermes pipeline v2. Because every time we won't go and check the runs and also we shouldn't wait for the customer to report it. Furthermore, we need some notifications to be triggered to confirm daily run has happened or not. Because we are unable to find out it is working or not.

### Problem Statement

In the legacy integration configuration, users can specify an email address to receive **alert notifications when an integration fails**. This capability provides immediate visibility into failures and enables faster response from PM, CX, or technical teams.

![Screenshot 2026-01-21 at 11.09.45 AM.png](Screenshot_2026-01-21_at_11.09.45_AM.png)

In **Hermes v2**, this functionality does not currently exist. When an HTTP or OpenAI step fails within a flow, there is no built-in alerting mechanism at the instance level. This creates a regression from legacy behavior and reduces observability for customers and internal teams.

Additionally, for scheduled integrations that run daily, there is **no confirmation mechanism to verify that the scheduler has successfully executed**. Teams are unable to proactively confirm whether scheduled runs are happening as expected, leading to potential silent failures where integrations stop running without anyone noticing until customers report issues. 

### Business Need

- Parity with legacy functionality
- Faster incident response
- Improved customer experience
- Reduced support dependency

### Functional Requirements

1. **Email Alert Configuration**
    - Configure Alerts on a separate screen, found below the Connections and Flows tabs in the Hermes sidebar.
    - In the configuration, allow users to add email addresses separately for each type of alert (daily schedulers or API call failures).
2. **Trigger Conditions**
    - An API call failed email alert should be sent **when the flow fails** with details of the step which failed.
    - The daily scheduler email alert should be sent as soon as daily scheduler runs successfully.
3. **Email Format**
    - **Failure Alert Email** should include:
        - Flow name
        - Step name/type
        - Failure indication
        - Exact timestamp of failure
        - Error message or reason for failure
    - **Daily Scheduler Confirmation Email** should include:
        - Subject: "[Hermes] Daily Scheduler Confirmation - [Flow Name] - [Date]"
        - Flow name
        - Scheduled run time
        - Execution timestamp
        - Execution status (Success/Completed)
        - Number of records processed (if applicable)
        - Link to view run details in Hermes

### Priority

**P1 – High**

This is a regression from legacy behavior and impacts operational visibility, customer trust, and support efficiency. Restoring this capability is critical for feature completeness in Hermes v2.

Speak to Palak and Yash about whether we need flow level alerts or global alerts. Aman to discuss with Vaibhav with ideas as well.