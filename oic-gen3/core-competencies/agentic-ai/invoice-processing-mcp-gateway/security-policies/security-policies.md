# Restrict Tools by Role and Mask Sensitive Invoice Data

## Introduction

Verify or create the five security policies used by the reference gateway: three tool filters and two PII policies. For a cloned project on a shared instance or an imported project on your own instance, check **MCP gateway → Security policies → View all** first. Open and verify each existing policy, completing any Draft configuration; create a policy only if it is missing. Work in your participant copy and retain the shared source project unchanged. The local and workspace filters include their full tool catalogs but restrict access by business role. The Linear filter exposes just one external tool.

Estimated Time: 10 minutes

### Objectives

In this lab, you will:

- Restrict local tools to Account Payable and workspace tools to Finance.
- Expose only save_issue from Linear.
- Mask selected financial and personal data on local-server responses.

### Prerequisites

This lab assumes you have:

- Completed Labs 3 and 4.
- Received the PII compartment and required OCI Language service permissions.
- Received business roles mapped to the test identities used at the gateway.

    > **Shared or own instance:** On the shared OICBootcamp instance, the assigned training users have already been added to the required business roles; retain those assignments and proceed with filter verification. If your assigned identity is missing, contact the instructor. On your own instance, have the instructor or authorized administrator complete **Settings → Business roles → Account Payable → Members → Add members → User** before testing. Detailed role-creation and user-assignment steps are in [Instructor Preparation, Task 2: Set Up Business Roles and Add Users](../instructor-guide/instructor-guide.md). The inspected payable role is named **Account Payable** (`ACCOUNT_PAYABLE`); select the actual configured role consistently if your own environment calls it Accounts Payable.

    > **Where role restrictions belong:** Business-role access is configured in a **Tool filter** under **Security policies**. The amount-limit **Business policy** in Lab 4 has a different purpose. The inspected reference assigns **Account Payable** to every selected local tool and **Finance** to every selected HITL workspace tool, with **Restrict access by business role** On in both filters. Have the instructor prepare these business roles and their authorized test-user mappings in the destination before continuing; entering a role in a tool filter does not assign that role to a user or grant Process Automation task participation.

## Task 1: Verify or Create the Local Tool Filter

1. On **MCP gateway → Security policies**, locate **Create Invoice** and open it if present. Verify its type is **Tool filter**. Only if missing, click **Add** or **+**, select **Tool filter**, and name it `Create Invoice`. Use **View all** if it is not visible in the compact list.

2. Verify or select the destination **Local MCP Server** and include the complete discovered catalog for the **eight project tools** verified in Lab 2. Refresh discovery if the imported selection contains stale or unavailable tools; use the identifiers actually discovered in Lab 3. A UI app may expose an additional generated app-callable operation: the inspected reference filter lists nine discovered entries, while the participant project has eight registered tool cards. Restrict every discovered operation used by the exercise; do not create an extra project tool just to match the reference count.

3. Under **Tool access**, turn **Restrict access by business role** **On**. If it is already On, retain it and verify the authorized roles below. Select the checkbox beside each tool to include it, or use the select-all checkbox to include the complete intended local catalog.

4. Click **Edit roles for selected tools**. In the roles panel, use **Search roles** to find **Account Payable**, select its checkbox, and click **Update**. For this workshop filter, verify that Account Payable is the intended selected role; correct any stale role selection only in your participant copy. Alternatively, use an individual tool's **Edit roles** button to set its role. If the role is missing, have the instructor resolve its destination business-role setup rather than selecting an unrelated role or turning restrictions Off.

5. Inspect every included tool's **Authorized roles** and confirm **Account Payable** appears. Use **Show selected** in the roles panel if needed to verify the selection, then close the panel with **Update** only when applying a participant change, or **Cancel** when inspecting without changes. Confirm the summary lists the intended discovered tool count and **Used roles: 1**, then click **Save** for any changes and confirm Configured. A pre-existing Configured filter still needs these server, tool, and role checks. The policy is enforced through the gateway after attachment and activation in Lab 6; role tests are in Lab 7, Task 2.

    > **Note:** The name **Create Invoice** is the policy's display name. The reference filter includes document, extraction, approval, knowledge-base, and invoice tools, not just the creation action.

## Task 2: Verify or Create the HITL Workspace Tool Filter

1. Open the existing **HITL Tool Filter** and verify its type is **Tool filter**. Add a new **Tool filter** named `HITL Tool Filter` only if it is missing.

2. Verify or select the destination **HITL Workspace MCP Server** and include all five verified workspace tools. Replace stale source-server references in your participant copy if necessary.

3. Under **Tool access**, turn **Restrict access by business role** **On** and select all five intended workspace tools. Click **Edit roles for selected tools**, search for **Finance**, select its checkbox, and click **Update**. Verify **Authorized roles: Finance** on every included tool and **Used roles: 1** in the summary. Correct stale participant role selections if necessary. If Finance is missing, have the instructor prepare the destination business role and user mapping before proceeding.

4. Verify the selected tools: `LIST_TASKS`, `LIST_TASKS_ACTION`, `SUBMIT_TASK_ACTION`, `GET_TASK_DETAILS`, and `UPDATETASKPAYLOAD`. Save the policy and confirm Configured. Applying Finance to only the UI entry is insufficient for this exercise; verify the callable task operations also carry that role. The Finance business-role restriction does not replace the task service's user identity and task-access checks.

## Task 3: Verify or Create the Linear Tool Filter

1. Open the existing **Linear Tool Filter**, or add a **Tool filter** with that name if missing. Verify or select the configured destination **Linear** server.

2. Inspect the existing tool selections. Retain them if only `save_issue` is selected; otherwise clear the selections and select only `save_issue`.

3. Leave **Restrict access by business role** off to match the reference. Gateway authentication and the downstream API key still apply.

4. Confirm that exactly one tool is selected and save. The denominator may differ from the 59 discovered tools in the reviewed reference.

## Task 4: Verify or Create the Financial Data PII Policy

1. Open the existing **Corporate PII - Financial Data** policy and verify its type is **PII detection**. Add a **PII detection** policy with that name only if missing. Verify each setting below for both reused and new policies.

2. Under **Detection**, select the instructor-provided compartment. Complete the [OCI Language prerequisites](https://docs.oracle.com/en/cloud/paas/application-integration/integrations-user/prerequisites.html) with your administrator if not already provisioned.

3. Clear any default detector selections. Select these two built-in detectors:

    - **Bank account (SWIFT)**
    - **Bank routing number**

4. Add a custom pattern labeled `US_BANK_ACCOUNT` with this expression:

    ```
    <copy>(?<![0-9A-Za-z-])(?!300000)(?!20[0-9]{2}(?:0[1-9]|1[0-2])(?:0[1-9]|[12][0-9]|3[01]))[0-9]{10,17}(?![0-9A-Za-z-])</copy>
    ```

    This is the reference workshop expression, not a universal bank-account validator. It matches selected digit sequences and includes exclusions; verify its effect with the supplied synthetic fixtures.

5. Under **Enforcement**, configure:

    | Field | Value |
    | --- | --- |
    | Scope | MCP server |
    | Enforcement Point | Response only |
    | Source MCP Server | Local MCP Server |

6. Under **Action**, configure:

    | Field | Value |
    | --- | --- |
    | Primary Action | Redact |
    | Enforcement Mode | MASK |
    | Masking Character | * |
    | Number of Characters Left Unmasked | 4 |
    | Unmask Options | `FROM_START` |

7. Review the policy summary and save. These settings apply to responses from the local server, not automatically to HITL workspace or Linear traffic.

## Task 5: Verify or Create the Personal Data PII Policy

1. Open the existing **Corporate PII - Personal Data** policy and verify its type is **PII detection**. Add a **PII detection** policy with that name only if missing. Verify the destination compartment, server, detectors, and action below even if the policy already shows Configured.

2. Select the assigned compartment, clear default selections, and enable only **Address** and **Telephone or fax (US)**. Do not add a custom regex pattern.

3. Set **Scope** to **MCP server**, **Enforcement Point** to **Response only**, and **Source MCP Server** to **Local MCP Server**.

4. Configure the action:

    | Field | Value |
    | --- | --- |
    | Primary Action | Redact |
    | Enforcement Mode | MASK |
    | Masking Character | * |
    | Number of Characters Left Unmasked | 0 |
    | Unmask Options | `FROM_END` |

5. Save the policy. Email and person-name detection are not enabled in this reference configuration.

## Task 6: Verify the Five Policies

1. Return to **MCP gateway**. Select **View all** under **Security policies** if the compact view displays only four entries.

2. Confirm that **Create Invoice**, **HITL Tool Filter**, **Linear Tool Filter**, **Corporate PII - Financial Data**, and **Corporate PII - Personal Data** all show **Configured**.

3. Record each verified policy's actual identifier, target server, direction, role, and selected tools or detectors. Retain one intended policy for each workshop purpose and avoid creating duplicates. Preserve unrelated policies. The reused or newly created policies must still be attached to the gateway in Lab 6; Configured status alone does not establish that attachment or prove runtime enforcement.

You may now **proceed to the next lab**.

## Learn More

- [Business and security policies for MCP Gateway](https://docs.oracle.com/en/cloud/paas/application-integration/aiagents/security-business-policies-mcp-gateway.html)

## Acknowledgements

* **Author** - Subhani Italapuram, Technical Director, Partner Enablement, Oracle Integration
* **Last Updated By/Date** - Subhani Italapuram, Dec 2026
