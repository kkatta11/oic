# Register the Invoice, Human-Task, and Linear MCP Servers

## Introduction

Configure the three downstream MCP server registrations supplied with the project. After cloning a project on a shared instance or importing it into your own instance, the MCP servers are **Draft**. Open each existing registration, verify its endpoint, supply the destination security settings, test it, and save it until it shows **Configured**. Create a registration only if it is missing. The local invoice server uses client credentials, the human-task workspace uses JWT user assertion, and Linear uses an API key. These downstream credentials are separate from the identity an MCP client presents to the gateway.

Estimated Time: 15 minutes

### Objectives

In this lab, you will:

- Configure and test the existing Draft local project MCP registration.
- Configure the human-task workspace registration with user identity propagation.
- Configure Linear, inspect discovered tools, and confirm all three registrations are Configured.

### Prerequisites

This lab assumes you have:

- Completed Lab 2 and recorded the participant project MCP URL.
- Received token endpoints, scopes, the local confidential application's credentials, and the workspace JWT settings from your instructor.
- Received an API key for the assigned Linear training workspace.

    > **Choose the instructions for your environment:** On a **shared OICBootcamp instance**, open the participant copy you cloned in Lab 1 and use the endpoints, credentials, workspace, and signing-key alias assigned by the instructor. On **your own instance**, open the project you imported in Lab 1 and use credentials and provider endpoints configured for your destination environment. Complete the separate HITL JWT setup lab for your own environment if the required signing key and identity-domain trust are not already prepared. In both cases, configure the existing Draft registrations in your copy; do not edit the shared source project or create duplicate registrations.

## Task 1: Register Local MCP Server

1. In your participant project, select **MCP gateway**. Under **MCP servers**, locate **Local MCP Server** in **Draft** status and open it. Its imported or cloned settings are a starting point and must be checked for this participant environment. Only if the registration is absent, click **Add** or **+**.

2. For an existing registration, retain its name and identifier and open its connection configuration. If you are creating a missing registration, enter `Local MCP Server`, review the generated identifier, and create it.

3. Configure these values:

    | Field | Value |
    | --- | --- |
    | MCP Endpoint | Participant project MCP URL from Lab 2; replace any endpoint still pointing to the shared source or export environment |
    | Security policy | OAuth 2.0 Client Credentials |
    | Access Token URI | Assigned identity-domain token endpoint |
    | Client ID and Client Secret | Assigned confidential application |
    | Scope | Assigned Oracle Integration resource scope |

4. On a **shared instance**, use your cloned participant project's MCP URL and the instructor-assigned client credentials and scope. On **your own instance**, use your imported project's MCP URL, your identity domain's token endpoint, and a confidential application's credentials and scope authorized for that destination. Do not retain source-environment credentials merely because other fields were copied.

5. Click **Test** and confirm success, then click **Save**. If your editor requires saving before testing, save first, run Test, and save any remaining changes. Inspect **Discovered tools**, return to **MCP gateway**, and confirm **Local MCP Server** shows **Configured** rather than Draft. Resolve authentication, endpoint, or discovery errors before continuing.

6. Reconcile the registered tools against the **eight tools** in Lab 2 and record the actual discovered identifiers. If tools are missing, verify the participant project's MCP server is enabled, the tools are Configured, and their underlying integrations are Active. Resolve differences before attaching policies.

## Task 2: Register HITL Workspace MCP Server

1. Under **MCP servers**, open the existing **HITL Workspace MCP Server** registration in **Draft** status. Retain its name and identifier. Add a registration with that name only if it is missing.

2. Set **MCP Endpoint** to the human-task workspace provider URL for this environment. On a **shared instance**, use the instructor-assigned provider. On **your own instance**, use a provider deployed and enabled in your destination environment, or an explicitly assigned accessible provider. The reference configuration uses a separate provider project, `ORCL-R-HITL_APPR_MCPAPP`. Do not assume the local invoice project's endpoint provides workspace tools or retain an inaccessible export-environment URL.

3. Select **JWT User Assertion for OAuth**. Enter the assigned **Access token URI**, **JWT Private Key Alias**, and **Scope**.

4. Expand **Optional properties** and configure **Issuer**, **Subject**, **Audience**, and **Signing Key ID** where required by the provider. On a **shared instance**, use the assigned settings and existing signing-key alias. On **your own instance**, use the values established by your JWT setup and provider configuration. The private-key alias must exist in the destination integration instance and match the configured identity-provider trust; an alias copied in a project does not install its signing key.

5. Click **Test**, confirm success, then **Save**; save before testing if required by your editor. Return to the project and verify this registration becomes **Configured**. Confirm that the catalog includes these five tools:

    | Tool | Purpose |
    | --- | --- |
    | `LIST_TASKS` | Present tasks for the logged-in user |
    | `LIST_TASKS_ACTION` | Retrieve that user's tasks |
    | `SUBMIT_TASK_ACTION` | Submit a task action |
    | `GET_TASK_DETAILS` | Retrieve task details |
    | UPDATETASKPAYLOAD | Update task payload |

6. Record the expected approver identity for the runtime exercise. A successful design-time test alone does not prove that the gateway will propagate the correct approver at runtime.

## Task 3: Register Linear

1. Under **MCP servers**, open the existing **Linear** registration in **Draft** status. Add a registration named `Linear` only if it is absent.

2. Configure these values:

    | Field | Value |
    | --- | --- |
    | MCP Endpoint | https://mcp.linear.app/mcp |
    | Security policy | API Key Based Authentication |
    | API Key | Shared instance: instructor-assigned training workspace key; own instance: key authorized for your chosen Linear workspace |
    | API Key Usage | Bearer authorization header shown below |

3. Configure the API-key substitution exactly as supported by the editor:

    ```
    <copy>-H Authorization: Bearer ${api-key}</copy>
    ```

4. Re-enter the API key when it is missing after cloning or importing; do not assume a masked or copied field contains a usable destination credential. Click **Test**, confirm success, then **Save**; save before testing if required by your editor. Return to the project and confirm **Linear** is **Configured**. Find `save_issue` in the discovered catalog. The reviewed reference discovered 59 tools; external catalogs can change, so the exercise depends on `save_issue`, not a fixed count.

## Task 4: Confirm Server Readiness

1. Return to **MCP gateway**, refresh if necessary, and confirm **Local MCP Server**, **HITL Workspace MCP Server**, and **Linear** all show **Configured**. This check applies to both a cloned shared-instance project and an imported own-instance project. If one remains Draft, reopen it, complete its required endpoint and security fields, resolve its Test error, and Save again. Do not proceed to policy configuration with a required registration still Draft.

2. Record the identifiers for the local, workspace, and Linear registrations. The reference identifiers are `LOCAL_MCP_SERVER`, `HITL_WORKSPAC_MCP_SERVER`, and `LINEAR`.

3. Leave Salesforce outside the workshop gateway. It is Draft and not selected in the completed reference.

4. Record the three successful test results and discovered catalogs. MCP server registrations become **Configured** after their connection configuration is completed; the gateway is activated separately in Lab 6. Activating the integrations in Lab 1 does not complete these Draft server registrations.

You may now **proceed to the next lab**.

## Learn More

- [Define MCP servers to manage](https://docs.oracle.com/en/cloud/paas/application-integration/aiagents/define-mcp-servers-manage.html)
- [Propagate user identity for MCP tool invocations](https://docs.oracle.com/en/cloud/paas/application-integration/aiagents/use-case-propagate-user-identity-mcp-tool-calls.html)

## Acknowledgements

* **Author** - Subhani Italapuram, Technical Director, Partner Enablement, Oracle Integration
* **Last Updated By/Date** - Subhani Italapuram, Dec 2026
