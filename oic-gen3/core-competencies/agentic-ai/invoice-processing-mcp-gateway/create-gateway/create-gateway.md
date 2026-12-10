# Create and Activate Invoice Processing Gateway

## Introduction

The gateway combines server registrations and policies into one client-facing endpoint. Reproduce the reference attachments and evaluation order in your participant project.

For both a cloned project on a shared instance and an imported project on your own instance, check for an existing **Invoice Processing Gateway** first. Reuse it after verifying its destination servers, policy attachments, and evaluation order. Create a gateway only if it is missing. Complete any Draft configuration in your participant copy and keep the shared source project unchanged.

Estimated Time: 10 minutes

### Objectives

In this lab, you will:

- Add three MCP servers to Invoice Processing Gateway.
- Attach the five security policies and one business policy.
- Order the pipelines, activate the participant gateway, and record client connection details.

### Prerequisites

This lab assumes you have:

- Completed Labs 1 through 5.
- Confirmed the instructor's gateway authorization mode and identity setup for business-role tests.

## Task 1: Verify or Create the Gateway

1. In your participant project's **MCP gateway** page, inspect **MCP gateways** and use **View all** if necessary. Open **Invoice Processing Gateway** if it already exists and continue with Step 3. Verify its settings even if it is already Configured or Active; status alone does not confirm that imported or cloned references match your destination.

2. Only if it is missing, click **Add** or **+**, enter `Invoice Processing Gateway`, review the generated identifier, and create it. Do not create a duplicate to repeat this lab.

3. Under **MCP servers**, verify or select the destination **Local MCP Server**, **HITL Workspace MCP Server**, and **Linear** registrations configured in Lab 3. All three must show Configured. Correct stale source-server references in your participant gateway. Do not select Salesforce.

## Task 2: Attach the Policies

1. Expand **Local MCP Server** under **Policies**. Verify that **Create Invoice** and **No Large Invoice** are attached on the **Request** side; add either attachment only if missing. Use the actual policy identifiers recorded in Labs 4 and 5 so you select the verified policies rather than similarly named duplicates.

2. Verify that **No Large Invoice** identifies the tool target `CREATE_INVOICE_ACTION` or your mapped equivalent.

3. On the local server's **Response** side, verify or select **Corporate PII - Financial Data** and **Corporate PII - Personal Data**.

4. Expand **HITL Workspace MCP Server** and verify or select **HITL Tool Filter**.

5. Expand **Linear** and verify or select **Linear Tool Filter**. If a required policy is absent, return to Lab 4 or 5 to configure it rather than creating an unverified replacement from this task.

6. Compare your attachments with this matrix:

    | Target | Policy | Type and placement |
    | --- | --- | --- |
    | Local MCP Server | Create Invoice | Server tool filter; shown under Request |
    | `CREATE_INVOICE_ACTION` on Local MCP Server | No Large Invoice | Business; Request |
    | Local MCP Server | Corporate PII - Financial Data | PII detection; Response |
    | Local MCP Server | Corporate PII - Personal Data | PII detection; Response |
    | HITL Workspace MCP Server | HITL Tool Filter | Server tool filter; shown under Request |
    | Linear | Linear Tool Filter | Server tool filter; shown under Request |

## Task 3: Set the Evaluation Order

1. Under **Policy evaluation order**, confirm that the **Request pipeline** contains **No Large Invoice** as its single business policy.

2. Verify that the **Response pipeline** has **Corporate PII - Financial Data** first and **Corporate PII - Personal Data** second. Use the ordering controls only if a change is needed.

3. Review the flow below and save the gateway.

    ![Request policy runs before the invoice action, and financial then personal PII policies run on the local response](images/invoice-policy-flow.png " ")

## Task 4: Activate the Participant Gateway

1. Check the participant gateway's status. If it is already **Active** and its verified configuration needs no changes, retain it and proceed to Task 5. If it is Draft or Configured, complete and save the preceding tasks, then open **Actions → Activate**. If an existing Active gateway needs changes, apply the destination editor's supported update/reactivation flow and verify the updated configuration is deployed. Perform these actions only on your assigned participant gateway.

2. Select **Audit** tracing for the workshop's synthetic payloads so that you can inspect policy evaluation during testing. Use **Production** tracing for workloads where payload capture is inappropriate.

3. Select the authorization mode specified by the instructor. If the exercise uses existing integration authorization, select **Use OIC integration authorization**. If dedicated gateway authorization is assigned, use its configured audience and scopes instead.

4. Complete activation when required and confirm the participant gateway is **Active**. Record the actual gateway identifier. Reusing an existing gateway does not remove the need to verify its deployed policy settings and run the Lab 7 tests. This exercise does not require deactivating or changing the reference gateway.

## Task 5: Record the Client Connection Details

1. Open **Actions → Run** to view the gateway connection details.

2. Record the current participant gateway's **MCP gateway URL**, token URL, audience, and scope, including when reusing an existing gateway. Replace any saved client settings that still point to the shared source or export environment. The URL follows this pattern:

    ```
    <copy>https://<integration-runtime-host>/mcpgw/v1/projects/<participant-project-identifier>/gateways/<gateway-identifier>/mcp</copy>
    ```

3. Use the assigned user-aware sign-in flow in Lab 7. A client-credentials token represents an application; it does not establish a Finance approver's identity merely because you are signed in to the Oracle Integration browser.

You may now **proceed to the next lab**.

## Learn More

- [Get the MCP gateway URL](https://docs.oracle.com/en/cloud/paas/application-integration/aiagents/get-mcp-gateway-url.html)

## Acknowledgements

* **Author** - Subhani Italapuram, Technical Director, Partner Enablement, Oracle Integration
* **Last Updated By/Date** - Subhani Italapuram, Dec 2026
