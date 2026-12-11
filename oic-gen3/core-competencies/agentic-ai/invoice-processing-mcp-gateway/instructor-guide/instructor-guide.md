# Prepare the Invoice Processing MCP Gateway Workshop

## Introduction

Use this instructor checklist before distributing the learner URL. The workshop reproduces the inspected reference governance settings in participant projects. The repository contains the written exercises and synthetic test data. Lab 1 links to the shared source project for cloning and the separately hosted Knowledge Base and Invoice Processing project archives for import into a learner-owned instance, in that order. Tenant credentials and a provisioned ERP are not bundled with the repository.

For a new environment, first select **Instructor Only: Configure a New Environment** in this workshop's navigation, or open the detailed [instructor environment lab](../instructor-environment/instructor-environment.md). It covers the two-project import, Object Storage and lookup updates, required integration activation, policy-document ingestion, and tool reference checks. This preparation is outside the participant workshop's 90-minute schedule; return here for gateway preparation and rehearsal.

Estimated Time: 60 minutes, plus environment provisioning

### Objectives

In this guide, you will:

- Provision the starter resources and identity mappings.
- Rehearse the governed invoice submission and approval paths.
- Confirm the evidence required before publishing a session.

### Prerequisites

This guide assumes you have:

- Administrative access to the training environment and its identity configuration.
- Access to **Invoice Processing-MCP GW** in the assigned shared integration instance or both the [Invoice Processing Knowledge Base project archive](https://objectstorage.us-phoenix-1.oraclecloud.com/p/GblUg7ZOAEVAvwHJMlI9QKyfUKldJg7iLLnXIwcDffg3LkCivCH7rXYYMik9x3Cj/n/oicpm/b/oiclivelabs/o/MCP%20Gateway/INVOICE_PROCESSI_KNOWLEDG_BASE.car) and the [Invoice Processing-MCP GW project archive](https://objectstorage.us-phoenix-1.oraclecloud.com/p/K525LiwYUHLFoLeVjLk1LPyp5q-AeiqeZC3dSIZm6Cr3RuJiMFWUiXWu0Z61yGeQ/n/oicpm/b/oiclivelabs/o/MCP%20Gateway/LRN2_INVO_PROC___KEYN_LV.car), plus the participant connection and identity setup.

## Task 1: Prepare Starter Resources

1. Direct shared-instance learners to clone **Invoice Processing-MCP GW** with a unique participant suffix; direct learners using their own instance to import `INVOICE_PROCESSI_KNOWLEDG_BASE.car` first and `LRN2_INVO_PROC___KEYN_LV.car` second, following Lab 1, Task 1. Verify that the invoice tool references the intended `KnowledgeBaseSearch` integration in `INVOICE_PROCESSI_KNOWLEDG_BASE`, and provision and activate that dependency before tool testing. Shared-instance ERP setup uses the connection provided by **OIC3BOOTCAMP**; own-instance ERP setup uses the learner's ERP details. After import, all imported connections and integrations are Draft. For shared-instance clones, verify inherited connection settings and shared references before use. Provide the endpoint and security settings learners need to configure, test, and save every connection. Have learners validate their integrations, create a deployment profile selecting all seven integrations and required human-task and decision resources, then activate that profile once. Confirm All Active at deployment level and Active for each integration before tool registration. Provision their ERP, File Server, Document Understanding, decision, and human-task dependencies.

2. Follow Lab 2, Task 3 to create the tool from the active **Create Invoice** integration. Enable **Expose as MCP App** and choose **Submits a form then shows a result** to generate the `CREATE_INVOICE` and `CREATE_INVOICE_ACTION` pair. Verify **KNOWLEDGEBASESEARCH** references the intended populated knowledge base, then reconcile the nine MCP capabilities through discovery. One MCP App entry exposes two generated tools; do not require nine separate project cards. Complete these checks before publishing the full-path exercise.

3. Provision a training workspace provider exposing the five HITL tools. Record its endpoint independently of the invoice project's local MCP endpoint.

4. Supply valid ERP business unit, supplier, site, and invoice dates; unique invoice-number guidance; training File Server paths; synthetic documents; and expected extracted fields. Include an invoice below the limit, one at the limit, one above it, and a non-invoice document. On shared OICBootcamp instances, use **`/upload/users`** as the base unless a different location is explicitly assigned. Give each learner a unique participant identifier and access to create their own **`/upload/users/<participant-id>/invoice_processing`** directory and upload the invoice files; alternatively, provision the directory for them. Confirm the required create/upload and list/read permissions for their assigned access. For each assigned instance, verify the invoice filenames under **Settings → File Server → Folders** and reconcile fixed directory settings or mapped request values in the participant integrations with that location. Learners record their full participant path as `<invoice-folder-path>` in **Lab 1, Task 5** and reuse it in Labs 2 and 7. A project import does not transfer the invoice files; learners using their own instance must create an appropriate folder, upload the files, and configure that actual path.

5. Use the bundled synthetic PII JSON as candidate data for a supported local-tool response. Add it through the starter integration's actual document or fixture mechanism. It is not a new MCP input schema or an executable integration export.

## Task 2: Configure Authentication and Roles

1. Supply the local-server client-credentials application, resource scope, token endpoint, and secret through the approved training credential channel. For integration connections, provide the configured shared ERP connection or ERP Cloud Host and Username Password Token credentials, plus the Process Automation task URL, JWT header and user-assertion payload JSON files, signing-key alias, token URI, and scope including offline_access. REST Trigger uses OAuth 2.0 Or Basic Authentication. Keep connection credentials separate from MCP server and gateway client credentials.

2. Provision the workspace signing key, identity-provider trust, alias, issuer, subject, audience, signing-key identifier, and resource scope required by JWT user assertion. Verify runtime propagation as the actual Finance approver.

3. Prepare business-role membership using the **Settings → Business roles** procedure below. Provide separate gateway test identities with Account Payable only, Finance only, both roles if needed, and neither role. Configure how those business roles resolve for the identity actually presented by the MCP client.

4. Rehearse the client sign-in flow. A browser's Oracle Integration login does not automatically determine the identity in a separately supplied MCP bearer token. Supply user-aware access for role separation and the HITL exercise rather than relying on an unrelated application token.

5. Supply the PII compartment and required OCI Language permissions. Provide a Linear test workspace, key, and team identifier. Do not commit tokens, private keys, confidential application secrets, or preauthenticated credential-download URLs.

### Set Up Business Roles and Add Users

1. Choose the branch for the training environment:

    | Environment | Instructor action |
    | --- | --- |
    | Shared OICBootcamp instance | The required business roles and assigned training users are already added. Verify the assigned user's membership and retain the existing setup; learners skip role creation and user assignment. If an assigned user is missing, have the shared-instance administrator correct that assignment. Do not recreate roles or replace existing members. |
    | Own integration instance | An authorized administrator must verify or create the business roles and add the intended destination users using Steps 2–8 below. Do not assume project import provisions the required instance-level membership. |

2. In the **destination** Oracle Integration instance, open the navigation menu and select **Settings → Business roles**. Use an administrator or role owner authorized to manage business roles. Ensure the intended test users already exist in the destination identity domain. Keep this setup in the destination; the reference instance is for inspection only.

3. Search for the payable role before creating it. The inspected reference uses **Account Payable**, identifier **`ACCOUNT_PAYABLE`**. The workshop's “Accounts Payable” function refers to this role; use the existing role selected by the tool filter rather than creating another role solely to change the spelling. If your own instance deliberately uses **Accounts Payable**, record its actual identifier and select that same role in every local tool's filter assignment.

4. If the role is absent on your own instance, click **Create**. In **Create role → Enter details**, enter Name **Account Payable**, accept or enter identifier `ACCOUNT_PAYABLE`, and provide a description such as **Users authorized to access the invoice-processing tools**. Click **Continue**, review the remaining creation steps, and complete the role setup. If a suitable role already exists, open it instead. Preserve unrelated roles and memberships.

5. Open **Account Payable → Members**. Click **Add members → User**. In the **Add users** panel, enter the intended destination user's name or sign-in identifier in **Search users**. Select the matching user carefully; verify the identity rather than choosing a similar display name. Repeat for each authorized payable participant. Use **Show selected** to review the intended selection, then click **Save** in the panel. Save any remaining pending changes on the role page if prompted.

6. Under **Members**, search for each added user and verify **Type: User** and **Status: Assigned**. Confirm the role shows **Configured**. If identity loading or search fails, resolve destination identity access with the administrator; do not substitute an unrelated user. Retain existing authorized members when adding workshop users.

7. Repeat the same verification or creation workflow for **Finance**, identifier `FINANCE`, and add the designated approver users. Keep an Account Payable-only test user, a Finance-only test user, and a separate user with neither role for negative testing. Add both roles to a user only when that combined access is intended. These steps assign users directly; do not add a client application merely to make a user-based test succeed.

8. Return to the participant project and verify **MCP gateway → Security policies**. The local **Create Invoice** tool filter must select the payable role you configured, while **HITL Tool Filter** must select Finance. Review **Authorized roles** for every included tool as described in Lab 5. User membership and filter authorization are separate settings; both must reference the intended business role.

9. After the participant gateway is configured and activated in Lab 6, sign in through the MCP client's user-aware flow as each test identity, obtaining a fresh session/token after membership changes. Execute Lab 7, Task 2's discovery and permitted/denied invocation tests. Record results without publishing member lists or credentials. Business-role membership does not grant underlying Process Automation workflow/task participation; provision that access through the separate HITL setup procedure as well.

### Prepare OAuth Clients for Claude and MCPJam

1. Prepare the client sign-in before Lab 7. On a shared instance, distribute the approved client registration details and assigned test users through the instructor channel; learners reuse them. On an own instance, an identity-domain administrator creates a dedicated client registration for the chosen MCP client. Keep it separate from `HITL_TASKS_JWT_CLIENT` and the local downstream-server client. [Oracle's Claude walkthrough](https://blogs.oracle.com/integration/connect-claude-to-your-oracle-integration-tools) supplies the pre-registered client approach.

2. Confirm the gateway is Active. Copy **Actions → Run** connection details and verify its actual authorization mode. Use that gateway's OAuth protected-resource metadata to identify the authorization server and scope; preserve encoded gateway/version identifiers. The blog's direct project-server endpoint is not the workshop test endpoint. See [gateway discovery](https://docs.oracle.com/en/cloud/paas/application-integration/aiagents/oauth-discovery-mcp-server-mcp-gateway.html).

3. In **OCI Console → Identity & Security → Domains → destination domain → Integrated applications → Add application → Confidential Application**, create a client named **Invoice Gateway Claude Client** or **Invoice Gateway MCPJam Client**. Under **OAuth configuration → Edit**, configure it as a client, enable **Authorization code** and **Refresh token**, and select **Confidential** client type. This workshop uses signed-in users rather than the client-credentials grant for role and task-identity tests. Follow [Oracle's OAuth grant configuration](https://docs.oracle.com/en/cloud/paas/application-integration/soap-adapter/using-oauth-2_0-grants-oracle-identity-domain-environments.html).

4. Set the client's redirect URL to the exact callback used by that client:

    | Client | Redirect URL |
    | --- | --- |
    | Claude custom connector | `https://claude.ai/api/mcp/auth_callback`; verify the current connector's callback when configuring |
    | MCPJam web/local/desktop | Copy the exact redirect URI shown by the selected MCPJam OAuth configuration; do not reuse Claude's callback or invent a localhost port |

5. Add the exact resource scope authorized for the gateway. With **Use OIC integration authorization**, select the destination Oracle Integration application resource scope ending in `urn:opc:resource:consumer::all`. Request `offline_access` where supported when testing refresh. With dedicated gateway authorization, use the gateway's assigned resource configuration instead. Do not use the Process Automation `/process` scope here. Submit the client configuration, Activate the application, and provide its Client ID/secret privately to the assigned client owner.

6. For OIC integration authorization, grant the connecting **users or groups** the required **ServiceInvoker** application role on the destination Oracle Integration instance application under **Oracle cloud services → Application roles**. Also prepare the **Account Payable** and **Finance** business-role memberships above. OAuth invocation permission, business-role filtering, and downstream task participation are separate checks. Rehearse with the actual signed-in identities.

7. Confirm the client can reach the runtime endpoint, identity-domain authorization/token endpoints, and public metadata through the approved network configuration. Claude's hosted connector performs exchanges from its service infrastructure; a reachable designer in a laptop browser is insufficient. Diagnose network restrictions with the administrator; do not disable security settings as a workaround.

8. Rehearse both a read-only call and app rendering with **Lab 7, Task 1**. For MCPJam pre-registration, configure the displayed callback in IAM before sign-in and inspect the OAuth trace for exact failures. Prepare a different authorized session for each test identity, record the client version, and verify token renewal when refresh is required. Client provisioning is outside the participant lab's 15-minute test estimate.


## Task 3: Rehearse the Reference Configuration

1. Confirm the participant gateway includes local, workspace, and Linear servers, with Salesforce excluded.

2. Reproduce the five security policies: local nine-tool Account Payable filter; workspace five-tool Finance filter; Linear save_issue-only filter without a business-role restriction; financial response masking with four characters unmasked `FROM_START`; and personal response masking with zero characters unmasked `FROM_END`.

3. Reproduce **No Large Invoice** on **`CREATE_INVOICE_ACTION`** and the response order financial then personal.

4. Verify the actual invoice form submission uses that governed action. Test edits from a permitted amount to an amount above the limit. If another tool or direct application endpoint performs creation, correct the participant action routing before demonstrating gateway enforcement.

5. Run all boundary tests with valid ERP data and separate invoice identifiers. Record schema validation, gateway decisions, and backend state independently. Include negative tests for missing and malformed amounts because the reference amount comparison is not complete input validation.

6. Rehearse allowed and denied role-based calls, Linear filtering, PII masking of actual local responses, approval and rejection, status retrieval, and test issue creation. Keep audit payloads synthetic.

## Task 4: Validate the Workshop Package

1. Open **workshops/tenancy/index.html** through an HTTP server serving the workshop directory or repository. Confirm that the LiveLabs renderer loads **manifest.json** and each local lab.

2. Check lowercase hyphenated names, matching folder and Markdown basenames, one H1 per lab, numbered task sections, estimated times, objectives, prerequisites, and acknowledgements.

3. Keep task code blocks and images indented by four spaces inside numbered steps. Use LiveLabs **copy** tags for copyable snippets. Maintain relative lab-local image and download paths.

4. Run the repository's LiveLabs Markdown validation and local link checks. Keep raster images at or below 1280 pixels in both dimensions, matching the image-size workflow.

5. Capture sanitized screenshots in each lab's **images** directory if adding UI illustrations. The included PNGs are architecture diagrams, not screenshots of the configured tenant. Do not reuse CRM screenshots as evidence of invoice settings.

## Task 5: Publish Only After Rehearsal

1. Confirm that every manifest destination opens, every fixture is downloadable, and the client supports the required interactive applications.

2. Record the tested product release, client version, provider tool names, identity setup, and expected outcomes in the session handout. Refresh tool counts if external catalogs change.

3. Reset only participant-owned test data according to the training environment's procedure. Keep the reference project unchanged.

## HITL JWT Setup

Use the separate [HITL JWT setup lab](../setup-hitl-jwt/setup-hitl-jwt.md) when provisioning participant environments. Assign unique client and certificate aliases on shared instances, or provide a configured shared connection. Prepare the participant project through Lab 1, Task 1 before configuring its connection. The setup adds 45 minutes when required.

Authorize the exact resource scope accepted by the destination task service and request it with `offline_access`; enable JWT assertion and Refresh token. The inspected OCW HITL Tasks connection uses an OIC audience scope ending in `:443urn:opc:resource:consumer::all`; other deployments may register `/process`. Follow Setup Task 7, Step 4 and preserve the full scope shown by IAM. Keep the IAM public-certificate alias aligned with JWT `kid`, and use the exact local OIC private signing-key alias in the connection. Supply environment-specific Client IDs, usernames, and endpoints separately. The downloadable workshop templates contain placeholders and no private keys.

## Acknowledgements

* **Author** - Subhani Italapuram, Technical Director, Partner Enablement, Oracle Integration
* **Last Updated By/Date** - Subhani Italapuram, Dec 2026
