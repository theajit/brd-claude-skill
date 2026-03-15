# Post to Krypton step automation

Complexity: Medium
Severity: High
Sprint: 193
Status: Not started
Ticket Link: https://thevetted.atlassian.net/browse/OS3-7218

Since the post to Krypton step is mandatory in Hermes flows and is mostly static, it would be extremely helpful to have a pre-set step that you can add to do that. Since most of the fields are static anyway, it would be an easier plug-and-play situation.

Connection: krypton connection

Step Types:

1. Update Search Request Status - this is always either SEARCH_COMPLETED or SEARCH_FAILED. Used in Refinitiv, Sayari, Windward, and Dow Jones - can be done from front-end itself
2. Get Company Response
3. Send Integration Data to Krypton
4. Loop Step to Create Screening Entity in Krypton: the body will always be different, but the rest will be the same. Also, it is always in a Loop and the loop step is just “create screening entity”, it’s just the list that will change - can be done from front-end 
5. Send Activity Alert as Event to Krypton
6. Update Unique ID