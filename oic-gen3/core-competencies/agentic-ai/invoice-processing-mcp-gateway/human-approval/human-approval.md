# Complete Human Approval and Create an Exception Issue

## Introduction

Separate the accounts payable user's task request from the Finance approver's task workspace. Then use the gateway's selected Linear capability to record a training exception. Human approval and invoice confirmation are separate interactions, and neither automatically overrides the amount policy.

Estimated Time: 10 minutes

### Objectives

In this lab, you will:

- Create an approval task and retain its identifier.
- Approve or reject through the Finance user's workspace.
- Retrieve the result and create a test issue with the selected Linear tool.

### Prerequisites

This lab assumes you have:

- Completed Lab 7.
- Received the business condition requiring approval, configured routing rules, and assigned Finance approver.
- Received the Linear test-team identifier and permission to create disposable workshop issues.

## Task 1: Request Approval as Account Payable

1. Sign in to the participant gateway as the **Account Payable** user.

2. Select a synthetic invoice meeting the instructor's approval condition. The amount policy is a hard denial above $100,000; use an invoice within that limit when demonstrating an approval followed by creation.

3. After establishing that approval is required, invoke **`APPROVAL_ROUTING`** and record the returned assignment. Do not invent a routing threshold that is not present in the assigned decision service.

4. Invoke **`HITL___REQUES_APPROV`** with the required schema-valid task data and returned assignment. Record the returned task identifier and requesting user.

## Task 2: Review the Task as Finance

1. Use the Claude or MCPJam connection prepared in Lab 7, Task 1 and authenticate separately as the assigned **Finance** approver. Verify the connector/account actually changed identity; opening another chat alone can retain the previous sign-in. Confirm this user has Finance business-role membership and the task service permissions required for the assigned task.

2. Use **`LIST_TASKS`** to open the task workspace in Claude chat or MCPJam Playground/app preview. Use **`LIST_TASKS_ACTION`** for a direct task-list check only when supported by its discovered visibility and permissions. Locate the exact identifier from Task 1. Inspect the actual result rather than accepting an assistant-generated list as proof of task access.

3. Confirm the runtime user and assignment. If the wrong user's tasks appear, inspect gateway sign-in and the workspace JWT identity-propagation configuration before continuing.

4. Open the task with **`GET_TASK_DETAILS`** or the interactive workspace. Review the synthetic invoice information and submit **Approve** using the workspace action backed by **`SUBMIT_TASK_ACTION`**.

5. On a separate task, repeat with **Reject**. Record the state returned by the provider rather than assuming a particular status string.

## Task 3: Retrieve the Outcome and Respect the Amount Limit

1. Return to the Account Payable session and call **`HITL___GET_TASK_STATU`** with the original task identifier.

2. Confirm that the returned status and response correspond to the Finance user's decision.

3. For an approved invoice within the amount limit, return to the invoice confirmation path and submit only after reviewing the form. A rejected task must not proceed to invoice creation in the workshop flow.

4. Verify in the training backend that approval did not itself create an invoice. Task approval, form confirmation, and successful backend creation need separate evidence.

5. Confirm that an approved invoice above $100,000 remains denied by **No Large Invoice**. Supporting an exception to that rule would require a separately designed authorization and policy path.

## Task 4: Create a Linear Training Exception

1. Inspect the discovered `save_issue` schema. Enter the assigned training **team** and a unique workshop title, omitting `id` when creating a new issue.

2. In the approved MCP client, enter the following prompt and replace the bracketed value with the assigned training team:

    ```
    <copy>Create a new issue in Linear team [assigned training team] titled "Invoice lab - amount policy denial". Describe that a synthetic invoice above USD 100,000 was blocked by the participant MCP gateway. Include the test instance identifier, but do not include bank details, credentials, or personal information.</copy>
    ```

3. Inspect the call and confirm that it uses the gateway's **Linear** `save_issue` tool. Record the returned issue identifier and URL.

4. Verify the issue in the assigned training workspace. Do not assume that `get_issue` is available through this gateway; the reference filter selects only `save_issue`.

## Task 5: Finish the Workshop

1. Complete the execution evidence record for task creation, approval, rejection, outcome retrieval, and Linear issue creation.

2. Follow the instructor's reset procedure for participant-created tasks, invoices, and issues. Do not delete shared resources or alter the reference configuration.

3. Review what you demonstrated: one gateway endpoint, separate downstream authentication methods, role-based local and workspace access, a one-tool Linear allowlist, invoice amount enforcement, response masking, and traceable execution evidence.

## Acknowledgements

* **Author** - Subhani Italapuram, Technical Director, Partner Enablement, Oracle Integration
* **Last Updated By/Date** - Subhani Italapuram, Dec 2026
