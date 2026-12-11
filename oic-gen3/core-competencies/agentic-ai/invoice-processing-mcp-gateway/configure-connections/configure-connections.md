# Prepare the Invoice Project and Configure Connections

## Introduction

After you import the project, all imported connections and all seven integrations are in **Draft** status. Configure, test, and save every connection, then create a deployment profile containing all seven integrations and activate the profile once. The steps below follow the connection types, security policies, shared-connection pattern, and deployment controls inspected in the reference project. Use the endpoints and credentials assigned to your training environment.

Estimated Time: 10 minutes

### Objectives

In this lab, you will:

- Open a participant copy of the invoice-processing project.
- Configure, test, and save every imported connection.
- Verify document-processing and approval dependencies.
- Create one deployment profile and activate all seven integrations together.

### Prerequisites

This lab assumes you have:

- Completed the Introduction prerequisites.
- Access to the shared OICBootcamp instance or your own Oracle Integration instance, and the connection details required for that environment. Use the matching clone or download/import path in Task 1.

## Task 1: Prepare the Invoice Processing-MCP GW Project

1. Sign in to the Oracle Integration instance you will use and select **Projects**. The workshop project name is **Invoice Processing-MCP GW**. Choose one of the two setup paths below.

2. **Shared integration instance (OICBootcamp):** Sign in to the shared integration instance assigned by your instructor, open **Projects**, and locate the existing **Invoice Processing-MCP GW** project. In the project list, open its **Actions** menu and choose **Clone**. Use **Invoice Processing-MCP GW** as the base name for your participant copy, append a unique participant suffix, and accept or enter a unique identifier. Complete the clone operation and open your new copy. Do not edit the shared source project.

3. **Your own integration instance:** Download both project archives below and import them into **your own Oracle Integration instance in the order shown**. The invoice project's `KnowledgeBaseSearch` tool references an integration in the separate Knowledge Base project, so import that dependency first.

    | Import order | Project download | Archive filename |
    | --- | --- | --- |
    | 1 — import first | [Invoice Processing Knowledge Base project archive](https://objectstorage.us-phoenix-1.oraclecloud.com/p/GblUg7ZOAEVAvwHJMlI9QKyfUKldJg7iLLnXIwcDffg3LkCivCH7rXYYMik9x3Cj/n/oicpm/b/oiclivelabs/o/MCP%20Gateway/INVOICE_PROCESSI_KNOWLEDG_BASE.car) | `INVOICE_PROCESSI_KNOWLEDG_BASE.car` |
    | 2 — import second | [Invoice Processing-MCP GW project archive](https://objectstorage.us-phoenix-1.oraclecloud.com/p/K525LiwYUHLFoLeVjLk1LPyp5q-AeiqeZC3dSIZm6Cr3RuJiMFWUiXWu0Z61yGeQ/n/oicpm/b/oiclivelabs/o/MCP%20Gateway/LRN2_INVO_PROC___KEYN_LV.car) | `LRN2_INVO_PROC___KEYN_LV.car` |

    - **First, import the Knowledge Base project:** Select **Projects → Add → Import**, choose `INVOICE_PROCESSI_KNOWLEDG_BASE.car`, review the project name and identifier, and complete the import. Confirm **Invoice Processing Knowledge Base** appears in **Projects** before proceeding. Preserve its supplied identifier `INVOICE_PROCESSI_KNOWLEDG_BASE` so the invoice tool can reference the intended source project. If that identifier already exists, verify that the existing project is the intended dependency before deciding whether to reuse it; do not overwrite an unrelated project.
    - **Second, import the Invoice Processing project:** Return to **Projects → Add → Import**, choose `LRN2_INVO_PROC___KEYN_LV.car`, review the imported name and identifier, and complete the import. Use **Invoice Processing-MCP GW** as the project display name, adding a unique participant suffix if needed. The archive filename can differ from the workshop project display name.
    - **Verify the dependency:** Open your imported invoice project, select **AI Agents → Tools**, and open `KnowledgeBaseSearch`. Under **Actions → View info**, verify that it references the **KnowledgeBaseSearch** integration in project `INVOICE_PROCESSI_KNOWLEDG_BASE`. Resolve missing or incorrect references before testing the tool.
    - **Prepare both projects for use:** Importing does not configure credentials, activate integrations, or prove that searchable knowledge-base content is available. Configure and test the required connections and knowledge-base dependencies in your own instance, activate the required Knowledge Base integrations, and verify that **KnowledgeBaseSearch** is Active before using its tool. Complete the remaining tasks in this lab to configure the invoice project and activate its seven integrations together. You do not need access to the shared instance for these downloads and imports.

4. Confirm that your participant **Invoice Processing-MCP GW** project contains these seven invoice integrations; the separate Knowledge Base project's integrations are additional dependencies:

    | Integration | Purpose |
    | --- | --- |
    | List Documents | Returns the documents available for processing |
    | Classify Document | Determines whether a document is an invoice or another document type |
    | Extract Invoice Data | Extracts invoice fields |
    | Approval Routing | Returns an approval assignment |
    | HITL - Request Approval | Creates an approval task and returns its identifier |
    | HITL - Get Task Status | Retrieves task status and response |
    | Create Invoice | Uses extracted data in the invoice creation flow |

5. Confirm that you are working in your participant copy of **Invoice Processing-MCP GW**. Do not overwrite or modify the shared source or reference project. If a resource is missing from the cloned or imported package, resolve it with the instructor before proceeding.

6. **After import into your own instance**, all imported connections and all seven integrations initially show **Draft**. Configure and test your own endpoints and credentials. **After cloning in the shared instance**, inspect the inherited connection status and shared-connection references; verify or configure them for your participant copy rather than assuming they are ready to use.

    | Connection | Role | Used by | Readiness check |
    | --- | --- | --- | --- |
    | REST Trigger | Trigger | REST-triggered invoice integrations | Configure/test after import; verify the participant configuration after cloning |
    | ERP Connection | Trigger and invoke | Create Invoice | Use the OIC3BOOTCAMP shared ERP connection on the shared instance, or your own ERP details on your instance |
    | `HITL_TASKS_JWT` | Invoke | HITL - Get Task Status | Configure/test participant settings or verify the approved shared connection |

7. Complete Tasks 2 through 6 for the connections and dependencies. Then create a deployment profile in Task 7 and activate it in Task 8 to activate all seven integrations together. Do not start integration execution while a required connection is still Draft or unresolved.

## Task 2: Configure and Test REST Trigger

1. In **Design → Integration**, locate **Connections** and open **REST Trigger** in your participant project. It is Draft after import; if cloning preserved a configured connection, verify its settings and test readiness before using it.

2. Under **Configure a connection**, reproduce these reference settings:

    | Field | Setting |
    | --- | --- |
    | Adapter | REST |
    | Role | Trigger |
    | Security policy | OAuth 2.0 Or Basic Authentication |
    | Access type | Public gateway |

3. Select **OAuth 2.0 Or Basic Authentication** under **Security**. The inspected trigger configuration has no target Connection URL or stored backend username/password fields. Do not enter an ERP URL or downstream MCP credentials here; callers authenticate when invoking the exposed integration endpoint.

4. Select **Public gateway**, matching the reference. Save if prompted, then click **Test** and confirm success. Resolve any reported configuration error before continuing.

5. Click **Save**, return to the project, and confirm **REST Trigger** shows **Configured** with configuration progress complete. This prepares the connection for use by the seven integrations; it does not activate them.

## Task 3: Configure ERP Connection for Your Instance

1. Open **ERP Connection** in your participant **Invoice Processing-MCP GW** project. Confirm the **Oracle ERP Cloud** adapter and **Trigger and invoke** role. Follow the path matching your instance below.

2. **Shared OICBootcamp instance:** Use the ERP connection shared by the **OIC3BOOTCAMP** project. If necessary, open that project to identify the instructor-assigned shared ERP connection, then return to **your participant project → ERP Connection**. Under **Use a shared connection**, select that shared Oracle ERP Cloud connection. Do not create a new set of ERP credentials or edit the source connection in OIC3BOOTCAMP.

3. Confirm the selected shared connection shows **Configured** and click **Save**. Your participant project's **ERP Connection** should show **Override** and **Configured**. Its ERP host and credentials come from the shared connection. If the connection is not available in the selector, ask the instructor to verify that it is shared and available to your project.

4. **Your own integration instance:** Select **Configure a connection** and enter **your own ERP connection details**:

    | Field | Setting |
    | --- | --- |
    | ERP Cloud Host | Your ERP base URL, such as `https://<erp-host>` |
    | Security policy | Username Password Token, matching the reference configuration |
    | Username | Your assigned ERP integration account |
    | Password | Password for that ERP account |
    | Access type | Public gateway, matching the reference configuration |

    Use the ERP host and account for your environment, not the Oracle Integration design URL or MCP client credentials. The OIC3BOOTCAMP shared connection belongs to the shared training instance; selecting it there does not configure an ERP connection in your own instance.

5. For your own ERP connection, save if prompted, click **Test**, confirm success, and click **Save**. Correct the ERP host, account, password, permissions, or network access if the test fails, then repeat it. Confirm the connection shows **Configured**.

6. For the shared-instance route, have the instructor confirm that the underlying OIC3BOOTCAMP shared ERP connection has a successful test. A project override may display the shared connection's configured status and **Save**, rather than a separate **Test** control. Keep any test or correction of the shared source connection with the instructor.

7. Return to your participant project and verify **ERP Connection** is ready through either its saved OIC3BOOTCAMP shared override or its successfully tested local configuration. Review the **Create Invoice** ERP connection reference and the required business unit, supplier, supplier site, invoice date, and invoice number fields.

## Task 4: Configure and Test the Human-Task Connection

1. If the JWT client, certificate trust, signing key, or JSON files are not yet provisioned, complete the separate [HITL JWT setup lab](../setup-hitl-jwt/setup-hitl-jwt.md) first. It covers creating `HITL_TASKS_JWT_CLIENT`, generating and importing the certificate/key pair, finding the private-key alias, preparing JSON files, and testing the connection. On a shared instance, use the instructor-approved shared connection when provided. Open the Draft **`HITL_TASKS_JWT`** connection in your participant project. Confirm the **REST** adapter and **Invoke** role.

2. Under **Configure a connection → Properties**, select **Connection type** `restUrl` and enter the assigned task-service URL:

    ```
    <copy>https://<process-automation-host>/process/api/v1</copy>
    ```

    The inspected connection uses a Process Automation REST API endpoint ending in `/process/api/v1`. This is not the HITL workspace MCP endpoint registered in Lab 3.

3. Under **Security**, select **OAuth using JWT User Assertion** and configure the fields below:

    | Field | What to enter |
    | --- | --- |
    | Access Token URI | `https://<identity-domain-host>/oauth2/v1/token` |
    | JWT headers in json format | Upload your completed JWT header JSON; its `kid` identifies the trusted IAM public certificate |
    | JWT payload in json format | Upload your completed user-assertion payload JSON with the assigned Client ID, username, and audience |
    | JWT Private Key Alias | Exact private signing-key alias from Settings → Certificates in this instance; the setup lab uses `oicidcs` |

4. Expand **Optional security** and enter the exact authorized destination **Scope**, following **Setup lab, Task 7, Step 4**. The inspected OCW HITL Tasks connection uses this pattern:

    ```
    <copy>https://<oic-primary-audience-host>:443urn:opc:resource:consumer::all offline_access</copy>
    ```

    Copy the exact full resource scope authorized for this client in IAM and accepted by the destination task service, then append a space and `offline_access`. Preserve registered separators exactly. Some deployments instead use `https://<process-automation-host>/process offline_access`; use that form only when registered for your target. The REST base URL ending in `/process/api/v1` does not determine which scope is required. On shared instances use the assigned settings; on your own instance verify the associated resource application and the client's authorized scopes. Enable JWT assertion and Refresh token as described in the setup lab. Leave **Access Token Request** empty for this configuration.

5. Select **Public gateway** under **Access type**. The inspected optional TLS, two-way SSL, and identity-keystore fields have no explicit values; retain the assigned defaults. Confirm that the signing-key alias exists and that the uploaded JSON files correspond to its trusted certificate and confidential application.

6. Save if prompted, click **Test**, and confirm success. If the test fails, check the task URL, token URI, JWT files, key alias, scope, and user permissions. Correct the participant settings and repeat the test.

7. Click **Save** and confirm the participant connection shows **Configured** with configuration progress complete. The reference connection is shared and Locked, so inspect it only; do not unlock or change it. If the instructor assigns an already configured shared connection, use the approved participant override instead.

8. Inspect **HITL - Request Approval** and verify its separate native human-task action dependency. Inspect **Approval Routing** and confirm the required decision service and approver assignment. Testing this REST connection alone does not deploy those resources.

## Task 5: Verify Document-Processing Dependencies

1. Before locating or selecting OCI resources, choose the region and compartment for your environment. Apply these defaults throughout the workshop wherever a region or compartment is requested, unless the instructor or a lab step explicitly specifies different values.

    | Environment | Region | Compartment |
    | --- | --- | --- |
    | Shared integration instance supplied through OICBootcamp | **US West (Phoenix)** — `us-phoenix-1` | **OICPM-Enablement** — compartment for OIC PM Training instances |
    | Your own integration instance | Select the region appropriate for your instance and the service or resource you are configuring | Select the compartment containing the required resource and for which you have access |

    In the **OCI Console**, use the region selector to choose the appropriate region, then use the service page's **Compartment** selector to choose the compartment. In an Oracle Integration configuration panel that requests these values, select the same assigned region and compartment. For shared OICBootcamp environments, use `us-phoenix-1` and **OICPM-Enablement** unless explicitly instructed otherwise. If an assigned resource is not visible, verify both selections and your access before continuing.

2. Inspect **List Documents**, **Classify Document**, and **Extract Invoice Data**.

3. Confirm that the referenced native File Server and Document Understanding services are available.

4. Locate the folder that actually contains your synthetic invoice files and record its full **File Server folder path** as `<invoice-folder-path>` for this workshop.

    - **Shared OICBootcamp instance:** Start from the File Server base path **`/upload/users`**. Using your configured SFTP client and assigned access, create a directory named with your unique participant identifier, then create an **`invoice_processing`** subdirectory inside it. Upload your assigned synthetic invoice files into that subdirectory. Your full invoice folder path is **`/upload/users/<participant-id>/invoice_processing`**. For example, a learner whose assigned identifier is `participant01` uses **`/upload/users/participant01/invoice_processing`**. Replace `<participant-id>` with your own assigned identifier; do not use another learner's directory. If you cannot create the directories, have the instructor or File Server administrator provision your folder and grant the required access. Use a different base path only when explicitly instructed.
    - **Your own instance:** Create or select an accessible File Server folder and upload the synthetic invoice files using your configured SFTP client. You can follow the same **`/upload/users/<participant-id>/invoice_processing`** structure if that base path exists and your account has access, or use the appropriate folder structure for your instance. Record the actual full folder path. Importing the project archive does not upload the invoice files into File Server.
    - **Find or verify the path:** A File Server administrator can open **Settings → File Server → Folders**, navigate into the folder containing the invoices, and copy the displayed current folder path. Verify the invoice filenames in the folder. If you do not have administration access, obtain the verified path from the instructor. See [Configure folders and view files](https://docs.oracle.com/en/cloud/paas/application-integration/file-server/configure-sftp-folders.html).

    `<invoice-folder-path>` is a placeholder for that verified value, not a literal folder name. On the shared instance, replace it with your complete participant path, such as `/upload/users/participant01/invoice_processing`, rather than only `/upload/users`. Use the full path with forward slashes as reported by File Server; a workstation path such as `C:\Invoices` or an OCI Object Storage URL is not the File Server folder path.

5. Review the File Server operations in **List Documents**, **Classify Document**, and **Extract Invoice Data** in your participant project. Wherever an operation's directory or folder value is configured with a fixed path, update it to the recorded `<invoice-folder-path>`. If the directory comes from a request field, mapping, or configuration value, update that actual source instead. If a downstream operation receives a document identifier or full file path returned by **List Documents**, preserve that returned reference rather than replacing it with only the folder path. Save any participant integration changes before the deployment-profile activation in Tasks 7 and 8.

6. Confirm that the identity used to access File Server can list the invoice folder and read its files. Use the recorded folder in **Lab 2, Task 1** to run **List Documents** after activation, and verify that the returned filenames match the files in that folder. Record a returned document identifier or full file path for subsequent classification, extraction, and gateway tests. If the result is empty or access is denied, check the actual file location, configured folder path, and permissions before proceeding.

7. Resolve any missing service dependencies before activating integrations. Keep a readiness record for ERP, File Server, extraction, routing, and human tasks, including the verified invoice folder path and sample filenames.

## Task 6: Confirm All Connections Are Ready

1. Open **Projects**, select your participant **Invoice Processing-MCP GW** project, then select **Connections** and review every imported connection.

2. Confirm **REST Trigger** and the locally configured **`HITL_TASKS_JWT`** have successful tests and show **Configured** after saving. For **ERP Connection**, confirm either a successfully tested local configuration or the saved **Configured** shared override, with its underlying test confirmed by the instructor. Apply the same checks to any additional imported connection.

3. If a connection still shows **Draft**, open it, complete its required properties and security fields, test it again, and save. Do not proceed until all required connections are configured and available to their integrations.

## Task 7: Create a Deployment Profile for All Seven Integrations

1. Return to **Design → Integration → Integrations**. Confirm each integration references the configured connections. Open any integration still requiring configuration, resolve validation or missing dependency errors, and save and close the designer. A deployment profile does not repair invalid integrations or configure Draft connections.

2. Select the project's **Deploy** tab and click **Create**. In the **Create deployment** panel, enter the following values and click **Create**:

    | Field | Value |
    | --- | --- |
    | Name | Invoice Processing Lab |
    | Identifier | Accept the generated identifier, or use your assigned participant identifier |
    | Description | All seven invoice integrations and their required project dependencies |

3. In the deployment editor, select **Integration**. Use **Choose integrations** to select all seven, or select them individually. For each selected integration, verify the intended version. The reference integrations are version **1.0.0**; use the corresponding version supplied in your participant project.

    | Integration to include | Required status after profile activation |
    | --- | --- |
    | List Documents | Active |
    | Classify Document | Active |
    | Extract Invoice Data | Active |
    | Approval Routing | Active |
    | HITL - Request Approval | Active |
    | HITL - Get Task Status | Active |
    | Create Invoice | Active |

4. Verify the editor's **Selected integrations** count is **7 of 7**. Existing profiles in a project can contain only a subset, so do not assume an imported profile already contains all seven integrations.

5. Select **Human in the loop** in the deployment editor and include the workflow used by **HITL - Request Approval**, with its intended version. A workflow is not automatically included just because its calling integration is selected.

6. Select **Decision** and include the decision used by **Approval Routing**, with its intended version. Include any other required project resources provided by the instructor. Keep MCP gateways out of this initial deployment; you configure and activate the workshop gateway in Lab 6.

7. Click **Save**, then **Go back** to the **Deploy** list. Confirm that your new profile appears. The **Flows** count can exceed seven when decisions and human-task workflows are included; use **Selected integrations: 7 of 7** to verify integration membership.

## Task 8: Activate the Deployment Profile Once

1. On the **Deploy** tab, point to the **Invoice Processing Lab** profile row and click its **Activate** control. The **Activate project** panel displays the deployment name.

2. Select the instructor's tracing level. For the synthetic workshop exercises, select **Audit** when payload inspection is required, then click **Activate** once. This starts activation of the resources selected in the profile; you do not need to activate each of the seven integrations separately.

3. Wait for activation to finish and refresh the deployment list. Confirm the profile status is **All Active**. If activation fails or is partial, inspect the reported resource errors, correct the participant connection or resource configuration, and retry the failed activation. Do not treat clicking **Activate** as proof that every selected resource succeeded.

4. Return to **Design → Integration** and select **View all 7 integration(s)**. Confirm every integration in the table above shows **Active**. Also confirm the selected decision and human-task workflow are ready for execution.

5. Proceed to Lab 2 for the read-only baseline test and tool registration. The MCP gateway itself is still configured and activated separately in Lab 6.

You may now **proceed to the next lab**.

## Learn More

- [Create and manage a project deployment](https://docs.oracle.com/en/cloud/paas/application-integration/integrations-user/create-manage-project-deployment.html)
- [Deploy a human-in-the-loop workflow](https://docs.oracle.com/en/cloud/paas/application-integration/human-loop/deploy-workflow.html)

## Acknowledgements

* **Author** - Subhani Italapuram, Technical Director, Partner Enablement, Oracle Integration
* **Last Updated By/Date** - Subhani Italapuram, Dec 2026
