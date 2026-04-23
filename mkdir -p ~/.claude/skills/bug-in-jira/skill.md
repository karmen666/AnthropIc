---
name: bug-in-jira
description: Generates a well-structured Jira bug description based on an issue reported by a client. 
Use this when a client message describing a problem is received, to convert it into a clear, organized, and actionable bug report in Jira.
---
Jira Bug Description Template: 
Use this when structuring a client-reported issue into a clear, actionable Jira ticket:

## Summary 
A concise title explaining the core issue (e.g., "Login fails for users with 2FA enabled").

## What
Briefly describe the problem reported by the client. 

Add preconditions of the issue, if any.

## Why
Explain the impact or urgency (e.g., "Blocks user access to critical features").

## Preconditions
List any required setup, configuration, or state needed before the issue occurs.

'''
<User account with specific role/permissions
Feature flag enabled
Specific environment (staging/production)
Specific app/browser version
Existing data in a certain state> 
''' 


## Steps to Reproduce
Step-by-step actions to trigger the bug (e.g., "1. Navigate to login page > 2. Enter valid credentials with 2FA...").
Include environment details (OS, browser, app version) if relevant.

## Expected vs. Actual Behavior
Expected: What should happen under normal conditions.
Actual: What currently happens (include error messages or screenshots if available).

## Additional Context
Link related tickets, PRs, or documentation.
Attach logs, screenshots, or client-provided examples.

'''
<Summary: Coloring condition is not applying to the model

Preconditions:
Go to https://bimsearch-staging.azurewebsites.net/
Open Office Building_english.rvt model
Select Walls category, Type Name parameter → [Create report]

Steps to reproduce:
Open the table in the separate table tab
Open setting for Type Name
Add coloring condition “unique value“ → [Apply]

Actual Result: The coloring is applied to the table, but not applied to the model: image

Expected Result: The coloring should be applied to both: the table and the model.>
'''
