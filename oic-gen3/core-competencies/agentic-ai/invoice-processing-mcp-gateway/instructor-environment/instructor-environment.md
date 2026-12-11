# Prepare a New Invoice Processing Training Environment

## Introduction

This lab is for **instructors preparing a new environment**. Import the Knowledge Base project before the Invoice Processing project, replace environment-specific resources, ingest the invoice-policy document, activate the required integrations, and verify the tool references before giving participants access.

Complete the configuration in the new destination instance. Treat existing training and reference projects as read-only. The separate [HITL JWT setup lab](../setup-hitl-jwt/setup-hitl-jwt.md) covers client creation, certificates, and JWT files; this instructor lab assumes those prerequisites are ready and does not repeat them. Instructor preparation is separate from the participant workshop's 90-minute schedule.

Estimated Time: 90 minutes, plus service provisioning and document ingestion

### Objectives

In this lab, you will:

- Import the Knowledge Base and Invoice Processing projects in dependency order, then provision the separate HITL approver provider.
- Configure Object Storage, lookups, native actions, and connections for the destination.
- Activate the three Knowledge Base integrations used by the training configuration and verify ingestion and search.
- Update the invoice project's connections, seven integrations, and tools.
- Record and resolve differences between the seven-tool training configuration and the expanded nine-tool demonstration.

### Prerequisites

This lab assumes you have:

- Instructor administration and development access to the destination Oracle Integration instance and its required OCI resources.
- File Server, Document Understanding, Knowledge Base, human-task, and decision capabilities available for the exercise.
- An approved copy of `invoice_processing_policies.pdf`, synthetic invoice files, and destination ERP test data. Project archives are not a substitute for uploading these files or ingesting knowledge-base documents.
- Required target identities, role assignments, and a tested HITL JWT configuration. Use the existing setup lab if these are not ready.
- Permission to create or use the target Object Storage bucket and to configure the destination integration service's resource access.

## Task 1: Record the Destination and Import Both Projects

1. Record your destination settings before importing. For shared OICBootcamp training environments, use the defaults below unless explicitly instructed otherwise. For another instance, record the appropriate values for that destination.

    | Setting | Shared training default or value to record |
    | --- | --- |
    | Region | `us-phoenix-1` — US West (Phoenix) |
    | Compartment | OICPM-Enablement — compartment for OIC PM Training instances |
    | Object Storage namespace | Namespace of the destination tenancy |
    | Policy-document bucket | `invoice-processing-livelab`, or the bucket you provision for this environment |
    | Policy document | `invoice_processing_policies.pdf`, or the approved equivalent supplied for the session |
    | Invoice File Server folder | `/upload/users/<participant-id>/invoice_processing` for each learner |
    | ERP connection | Destination-local ERP configuration or an approved shared connection available in that instance |
    | Knowledge Base project identifier | `INVOICE_PROCESSI_KNOWLEDG_BASE` |
    | Knowledge Base identifier | `INVOICE_POLICY_KNOWLEDG_BASE` |
    | Invoice project display name | Invoice Processing-MCP GW, with an environment or participant suffix if needed |

2. Download the archives and import them in this order:

    | Order | Download | Archive filename |
    | --- | --- | --- |
    | First | [Invoice Processing Knowledge Base](https://objectstorage.us-phoenix-1.oraclecloud.com/p/GblUg7ZOAEVAvwHJMlI9QKyfUKldJg7iLLnXIwcDffg3LkCivCH7rXYYMik9x3Cj/n/oicpm/b/oiclivelabs/o/MCP%20Gateway/INVOICE_PROCESSI_KNOWLEDG_BASE.car) | `INVOICE_PROCESSI_KNOWLEDG_BASE.car` |
    | Second | [Invoice Processing-MCP GW](https://objectstorage.us-phoenix-1.oraclecloud.com/p/K525LiwYUHLFoLeVjLk1LPyp5q-AeiqeZC3dSIZm6Cr3RuJiMFWUiXWu0Z61yGeQ/n/oicpm/b/oiclivelabs/o/MCP%20Gateway/LRN2_INVO_PROC___KEYN_LV.car) | `LRN2_INVO_PROC___KEYN_LV.car` |

3. In the **destination** Oracle Integration instance, select **Projects → Add → Import**, choose `INVOICE_PROCESSI_KNOWLEDG_BASE.car`, review the name and identifier, and finish the import. Confirm **Invoice Processing Knowledge Base** appears in Projects. Preserve its supplied identifier when possible; if you choose another identifier, update the consuming tool's project reference later.

4. Repeat **Projects → Add → Import** with `LRN2_INVO_PROC___KEYN_LV.car`. Set the display name to **Invoice Processing-MCP GW**, adding a unique suffix when required. Keep unrelated existing projects intact. The archive filename and display name do not need to match.

5. Inventory the imported connections, integrations, knowledge base, workflow, decision, and tools. Imported integrations and connections require destination configuration before activation. Do not treat the source environment's Active or Configured status as proof that imported resources can run.

## Task 2: Prepare the Object Storage Bucket and Files

1. In the **OCI Console**, select the destination region, then open **Storage → Object Storage & Archive Storage → Buckets**. Select the destination compartment. On shared OICBootcamp instances, use **us-phoenix-1** and **OICPM-Enablement** unless a different location is explicitly assigned.

2. Create or select the bucket for the policy documents. The inspected training ingestion action selects **`invoice-processing-livelab`**. For a new environment, use that name when available or record your own bucket name. Keep the bucket private and arrange access for the destination integration service through the environment's approved IAM configuration.

3. Open the bucket's object list and upload the approved `invoice_processing_policies.pdf`. Record its exact object name, including any prefix and letter case. Record the namespace, compartment, and region from this bucket's details for the configuration steps below.

4. Keep the two file locations distinct:

    | Content | Location | Consuming operations |
    | --- | --- | --- |
    | Invoice-processing policies | Destination Object Storage bucket and ingested Knowledge Base | Knowledge Base ingestion and search |
    | Synthetic invoice PDFs/images | Participant File Server folders | List Documents, Classify Document, and Extract Invoice Data |

5. Verify that the destination Oracle Integration service can list and read the bucket's policy objects and can write objects if you will use attachment upload. Have the OCI administrator correct resource-principal or service-access permissions if the bucket selector is empty or an operation is denied. A bucket's existence and an instructor's ability to browse it do not establish the integration service's access.

## Task 3: Update the Knowledge Base Lookup

1. Open **Projects → Invoice Processing Knowledge Base → Integration → Lookups → ConfigurationsLookups** in the destination instance.

2. Update **PropertyValue** for `KnowledgeBaseObjectStorageBucket` to the exact destination bucket name recorded in Task 2. For a matching training deployment, enter `invoice-processing-livelab`. Preserve the **PropertyName** spelling.

    | PropertyName | Inspected value or destination action |
    | --- | --- |
    | `KnowledgeBaseObjectStorageBucket` | The inspected lookup still contained `invoice_policies`; align it with the actual destination bucket selected in the native storage actions, such as `invoice-processing-livelab` |
    | `OCIGenerativeAIEndpoint` | Imported value `inference.generativeai.us-chicago-1.oci.oraclecloud.com`; review if using the embedding-registration/OpenSearch utility |
    | `OpenSearchCompartmentOcid` | Replace any source compartment identifier with the destination value if using that utility; obtain the value from your destination compartment |
    | `OCIGenerativeAIModelId` | Imported value `cohere.embed-v4.0`; review model availability if using that utility |
    | `MaxChunkSizeInTokens` | Imported value `4096`; review alongside the selected ingestion/model configuration |

3. Click **Save** after updating the lookup. The bucket discrepancy above was observed during the source review; it is a configuration item to reconcile, not proof that a source ingestion run succeeded or failed. Check the storage request mappings as well as the action selectors because mapped values can determine the effective runtime bucket.

4. Keep embedding-provider settings separate from the workshop's default OCI region. The imported endpoint explicitly names **us-chicago-1**. Do not replace that hostname with Phoenix merely to match the instance region. If you enable the optional legacy utility, configure a supported endpoint/model pair and the required destination access. Unused legacy lookup rows do not require activating the utility.

## Task 4: Configure Knowledge Base Connections and Native Actions

1. In the Knowledge Base project, open **Connections** and review the following inventory:

    | Connection | Role and inspected state | Destination action |
    | --- | --- | --- |
    | `KnowledgeBaseSearchTrigger` | REST, Trigger, Configured; OAuth 2.0; Public gateway | Select OAuth 2.0, retain Public gateway for the training endpoint, Test, Save, and verify Configured |
    | `RagFileIngestTrigger` | REST, Trigger, Configured; OAuth 2.0; Public gateway | Configure the same security policy and access type, Test, Save, and verify Configured |
    | REST Connection | REST, Trigger; used by the optional pattern and embedding-registration utilities | Configure and test if you will enable those utilities; do not substitute it for the search trigger |
    | `OpenSearchConnection` | Invoke, Draft in the reviewed project | Configure only if enabling the OpenSearch embedding-registration utility |
    | `LLM_Connection` | Dependency of the optional ReAct pattern | Configure only if enabling that pattern |

    The two training search/ingestion trigger connections use **OAuth 2.0**, while the invoice project's **REST Trigger** uses **OAuth 2.0 Or Basic Authentication**. Keep these policies aligned with their respective connections.

2. Open **ObjectStoreKnowledgeBaseIngestion** in the destination project. If already active in this new environment, deactivate that destination integration before editing its design. Open the native **OCI Object storage** action **ListDocumentsInBucket** and select:

    | Field | Setting |
    | --- | --- |
    | Resource type | Manage objects |
    | Operation | List objects |
    | Compartment | Destination compartment; the inspected selection was `oicpm/OICPM-Enablement` |
    | Bucket | Destination policy bucket; the inspected action selected `invoice-processing-livelab` |

3. Complete the action wizard and inspect its preceding request mapper. Align any mapped namespace, bucket name, object prefix, and other target-specific values with Task 2. Preserve the lookup expression when the integration intentionally obtains the bucket from `ConfigurationsLookups`; update the lookup value rather than leaving a conflicting fixed literal elsewhere.

4. In the same integration, expand **ForEachObjectStorageFilesInBucket** and review **GetDocumentContent**. Re-select the correct destination storage resources and inspect its request mapper. Preserve the mapping that identifies each listed object. The listing and content retrieval must read the same destination bucket and intended prefix.

5. Review **RAG ingest → IngestSingleDocument** and confirm it targets the destination **Invoice Policy Knowledge Base**. Preserve its document-content and metadata mappings. Resolve validation errors and investigate mapping warnings before saving; do not delete a mapping simply because its source reference changed after import.

6. Open **KnowledgeBaseUploadAndIngestFiles** and review each native **OCI Object storage** action and its request mapping. Update the destination compartment, bucket, namespace, and any fixed object references. Check its RAG ingest action targets the same destination knowledge base. This integration uploads attached documents and ingests them; test it with its actual attachment schema, not with the search integration's JSON.

7. Open **KnowledgeBaseSearch** and confirm the flow remains **KnowledgeBaseSearchTrigger → request mapping → RAG search → response mapping**. Inspect the RAG search action and select the destination **Invoice Policy Knowledge Base**. Verify that the four request parameters remain mapped correctly and save the integration.

8. Under the project's **Knowledge base** tab, open **Invoice Policy Knowledge Base** and verify its destination resource configuration and availability. Preserve the identifier `INVOICE_POLICY_KNOWLEDG_BASE` where possible and resolve any invalid reference in the ingestion and search actions. An imported Configured knowledge base can have **zero documents**; document readiness is verified after ingestion in Task 6.

## Task 5: Activate the Required Knowledge Base Integrations

1. Return to the Knowledge Base project's integration list and compare it with the reviewed configuration:

    | Integration | Version | Source review state | Role in this environment |
    | --- | --- | --- | --- |
    | KnowledgeBaseSearch | 1.0.0 | Active, Audit tracing | Required search endpoint used by the invoice tool |
    | ObjectStoreKnowledgeBaseIngestion | 26.7.0 | Active, Audit tracing; No schedule defined | Ingests policy documents from Object Storage |
    | KnowledgeBaseUploadAndIngestFiles | 26.7.0 | Active, Audit tracing | Alternative ingestion through file attachments |
    | ReAct Pattern Intg | 26.4.0 | Configured | Optional; not needed just to expose KnowledgeBaseSearch |
    | Register OCI Generative AI Embedding Models | 1.0.0 | Configured | Optional OpenSearch setup utility |

2. In the destination Knowledge Base project, select **Deploy → Create** and create a deployment profile such as **Invoice Knowledge Base Training**. Select the intended versions of the **three required search/ingestion integrations** above and review their dependencies. Save the profile.

3. Activate the profile with **Audit** tracing for synthetic training data. Wait for completion, then verify that each of the three integrations shows **Active**. If activation is partial, correct the destination configuration or validation issue and retry. Do not include a utility with an unresolved Draft connection merely to make every imported row Active.

4. For **ObjectStoreKnowledgeBaseIngestion**, preserve manual execution if matching the reviewed configuration: **Active** and **No schedule defined** are compatible. Define a recurring schedule only if your training session requires one; activation alone does not run an ingestion job.

## Task 6: Ingest the Policy Document and Prove Search Works

1. Confirm that the bucket contains the approved policy document and that all storage selectors, lookup values, and mappings agree on that bucket and object location.

2. In the destination project, run **ObjectStoreKnowledgeBaseIngestion** once using its available **Run** action. Review any run parameters before submitting. Alternatively, invoke **KnowledgeBaseUploadAndIngestFiles** with its documented attachment request. Choose one controlled ingestion route for the initial document to avoid accidentally processing it twice.

3. Open **Observe** and inspect the execution, including **ListDocumentsInBucket**, **GetDocumentContent**, and **IngestSingleDocument**. Record the completion outcome and any ingested/skipped document counts. Investigate skipped or failed files rather than treating an Active integration as evidence of ingestion.

4. Open **Knowledge base → Invoice Policy Knowledge Base** and refresh its document list. Confirm the expected policy document appears. The reviewed destination had **0 documents / 0 KB**, so instructors must complete this data-loading step before expecting relevant search results.

5. Select **Test search result** and use a question answered by your approved policy document. Then run the **KnowledgeBaseSearch** integration using its generated request schema. The following illustrates its four input values; place them in the request structure shown by your imported endpoint:

    ```json
    <copy>{
      "SemanticSearchQuery": "What approvals are required before an invoice can be processed?",
      "TextSearchQuery": "",
      "maxResults": 3,
      "augmentResponseWithSurroundingTextChunksCount": 0
    }</copy>
    ```

6. Confirm the integration returns relevant policy text and its document reference. Keep this result as baseline evidence before testing the tool through a client. Empty results require checking document ingestion, the selected knowledge base, and query mapping; a successful HTTP response alone does not prove useful retrieval.

## Task 7: Configure the Invoice Project Connections and Files

1. Open the destination **Invoice Processing-MCP GW** project and select **Connections**. Reproduce these connection patterns using destination values:

    | Connection | Configuration to reproduce |
    | --- | --- |
    | REST Trigger | REST adapter, Trigger, OAuth 2.0 Or Basic Authentication, Public gateway; Test and Save |
    | ERP Connection | Oracle ERP Cloud, Trigger and invoke; the reviewed project uses a Configured shared override named `ERP_CLOUD` |
    | `HITL_TASKS_JWT` | REST, Invoke, OAuth using JWT User Assertion; use the already prepared destination JWT settings and Test/Save |

2. For a shared training instance, select the approved ERP connection supplied through the assigned training project, such as **OIC3BOOTCAMP**, and verify the chosen connection is Configured. For your own instance, configure the destination ERP Cloud Host and **Username Password Token** credentials. A shared override from another instance does not automatically exist here. Verify the saved configuration and underlying connection test before activation.

3. For `HITL_TASKS_JWT`, verify the target Process Automation base URL ending in `/process/api/v1`, destination token endpoint, exact local signing-key alias, matching JWT files, and exact IAM-authorized task-service scope plus `offline_access`. The inspected OCW provider uses the associated OIC audience form ending in `:443urn:opc:resource:consumer::all`; use `/process` only when registered for the destination. Refer to Setup Task 7, Step 4; this task reconnects the imported project to the prepared configuration.

4. Provision participant folders under **`/upload/users/<participant-id>/invoice_processing`** and upload the synthetic invoice documents. For a private instance, use its appropriate folder layout. Record the actual folder and filenames; do not confuse invoice File Server paths with the policy-document Object Storage bucket.

5. Test and save the required connections. Confirm **Configured** status, verify list/read access to the invoice folders, and prepare destination-valid ERP business unit, supplier, site, dates, and unique invoice numbers.

## Task 8: Update the Seven Invoice Integrations

1. Review all seven integrations in the destination invoice project. The inspected training project has version **1.0.0** of each integration Active with **Audit** tracing. If editing an already active destination integration, deactivate that destination version first or use the destination's supported versioning procedure.

    | Integration | Environment-specific review and update |
    | --- | --- |
    | List Documents | Review the mapper before native File server **GetDocuments**. Set or map the verified participant invoice folder and preserve the response document references |
    | Classify Document | Review native File Server access, the source document reference, and Document Understanding's destination compartment/region/resource settings |
    | Extract Invoice Data | Review the same file-reference chain and destination Document Understanding settings for invoice extraction |
    | Approval Routing | Inspect the routing logic and any referenced decision; replace source-environment user/group assignments with valid destination approvers |
    | HITL - Request Approval | Rebind the native human-task action and workflow/form dependencies to the destination project; preserve input/output mappings and approval assignment |
    | HITL - Get Task Status | Verify the `HITL_TASKS_JWT` reference, task-service path, task identifier mapping, and response mapping |
    | Create Invoice | Verify the ERP connection reference and destination ERP input mappings; retain the intended creation operation |

2. For File Server actions, update the real source of the directory value: a mapper literal, request parameter, or configuration value. Use `/upload/users/<participant-id>/invoice_processing` for the assigned participant, or map the participant's verified request value when the design supports it. Keep full file paths and identifiers returned by **List Documents** intact through classification and extraction.

3. For native OCI services, use the destination region and compartment. Shared OICBootcamp defaults are **us-phoenix-1** and **OICPM-Enablement** unless explicitly overridden. Re-select imported service references that point outside the destination environment. Confirm the integration service has permission to invoke the required service.

4. Open the human approval workflow, review its assignee or assignee expression, and select the active destination form. Ensure the routing result resolves to a destination user/group and that the approver can access the assigned task. Rebind any imported workflow/decision reference rather than retaining a source project identifier accidentally.

5. Save and validate the edited integrations. In **Deploy**, create the invoice deployment profile, select **all seven integrations**, and explicitly include the required human-task workflow and decision. Activate once, wait for **All Active**, and verify each integration is Active. These seven invoice integrations are separate from the three Knowledge Base integrations activated earlier.

## Task 9: Rebind and Verify the Invoice Tools

1. Select **AI Agents → Tools → View all** in the destination invoice project. The reviewed training copy contains these **seven configured tools**:

    | Tool | Source integration |
    | --- | --- |
    | KnowledgeBaseSearch | KnowledgeBaseSearch in the separate Invoice Processing Knowledge Base project |
    | List Documents | List Documents in the invoice project |
    | Classify Document | Classify Document in the invoice project |
    | Extract Invoice Data | Extract Invoice Data in the invoice project |
    | Approval Routing | Approval Routing in the invoice project |
    | HITL - Request Approval | HITL - Request Approval in the invoice project |
    | HITL - Get Task Status | HITL - Get Task Status in the invoice project |

2. Open each tool's information panel through **Actions → View info** or **Edit info**, as available in the installed release. Verify its source project and integration. For the six invoice tools, select the destination invoice project; for **KnowledgeBaseSearch**, select `INVOICE_PROCESSI_KNOWLEDG_BASE` and its **KnowledgeBaseSearch** integration. Use an approved shared source only when it is intentionally available in this same destination instance.

3. If a tool is missing or points to the wrong integration, create or correct it in the destination project. Select **AI Agents → Tools → Add**, choose the integration-backed tool option, and select the intended project and active integration. The integration's **Create agentic AI tool** action is another available creation path. Inspect imported tools before creating duplicates.

    For **KnowledgeBaseSearch**, start from the invoice project's **AI Agents → Tools → +**. In **Create tool**, select Type **Integration**, clear/remove the preselected invoice project from the **Project** field, search for **Knowledge Base**, and select the destination **Invoice Processing Knowledge Base** project (`INVOICE_PROCESSI_KNOWLEDG_BASE`, or its assigned copy). Then select its active **KnowledgeBaseSearch** integration, use Name **KnowledgeBaseSearch** and Identifier `KNOWLEDGEBASESEARCH`, and click **Create**. Clearing the Project field changes the source selection only; do not delete a project. The tool remains in the invoice project and references the integration in the separate Knowledge Base project. Participant instructions are in **Lab 2, Task 2, Steps 4–11**.

4. For **KnowledgeBaseSearch**, retain identifier **`KNOWLEDGEBASESEARCH`** and configure the four parameters to reproduce the reviewed training copy:

    | Parameter | Type | Visible | Required | Constant/default |
    | --- | --- | --- | --- | --- |
    | `SemanticSearchQuery` | String | Yes | No | No constant; no default shown |
    | `TextSearchQuery` | String | Yes | No | No constant; no default shown |
    | `maxResults` | Number | Yes | No | No constant; no default shown |
    | `augmentResponseWithSurroundingTextChunksCount` | Number | Yes | No | No constant; no default shown |

    The reviewed training copy uses the search description for both **Description** and **Guidelines**, explaining semantic, hybrid, and text search against a knowledge base. These settings differ from the earlier reference configuration that hid text search and fixed the surrounding-chunk count. Follow the training configuration above when reproducing this environment. Send an explicit search query and result limit during the smoke test even when the tool does not mark them Required.

5. For the remaining six tools, preserve the imported request/response schema and review Visible, Required, Constant, and Default settings against the active destination integration. Expose document references and task identifiers needed by the client; remove stale participant paths or source-user values from fixed parameters. Keep **Approval Routing** guidance clear that it is used after determining that approval is required. Keep **HITL - Get Task Status** guidance tied to the identifier returned by the request-approval tool.

6. Save each tool and confirm it is Configured. Run a controlled **KnowledgeBaseSearch** call and compare its policy text with the baseline integration result. Then exercise document listing, classification, extraction, approval routing, task creation, and status retrieval using synthetic data in the destination environment.

7. Reconcile the catalog before publishing the expanded workshop. The reviewed training project has **seven tools**, while the participant exercises use **nine MCP capabilities** including the invoice form/action pair. Follow Lab 2, Task 3: create a tool from the active **Create Invoice** integration, turn **Expose as MCP App** On, and choose **Submits a form then shows a result**. Oracle Integration generates `CREATE_INVOICE` and `CREATE_INVOICE_ACTION` together. Verify both through MCP discovery and refresh the policy bindings. One MCP App entry exposes two tools, so the nine-capability catalog does not require nine separate project cards. The seven Configured tools observed in the reference project alone do not validate the completed catalog.

## Task 10: Import the HITL Approver Project into the Destination

> **Recipe installation alternative:** If the destination catalog offers **Human in the loop — AI chat client | Check your inbox and approve tasks**, follow [Setup lab, Task 9](../setup-hitl-jwt/setup-hitl-jwt.md) to install that recipe into your own environment instead of importing an archive. The inspected recipe code is `ORCL-R-HITL_APPR_MCPAPP`, version `27.01.0000`. Reuse an existing suitable installation, and use the shared instructor-managed provider on OICBootcamp instances. After installation, continue with Tasks 11–14 below for destination configuration and verification. Choose one provisioning route; do not install and import duplicate providers. Keep the reference instance unchanged.

1. Obtain the instructor-approved project archive for **Check your inbox and approve tasks**, reference identifier `ORCL-R-HITL_APPR_MCPAPP`. This is a separate provider project from Invoice Processing-MCP GW. No download URL for this archive is supplied in this workshop; obtain the `.car` file from the project owner or use the source project's **Export** action when authorized. Exporting a copy does not require editing, deleting, deactivating, or redeploying the source. Keep its original integrations, tools, connections, and deployments intact.

2. Sign in to the **destination** instance. On shared OICBootcamp environments, select **us-phoenix-1** and **OICPM-Enablement** unless assigned otherwise. For your own environment, use its appropriate region and compartment. Select **Projects → Add → Import**, choose the approved archive, review the project name and identifier, and complete the import. If the identifier already exists, use an assigned unique identifier; do not overwrite an unrelated project. Record the destination identifier for its MCP URL and UI resource bindings.

3. Open the imported project and inventory these integrations. These versions were inspected in the reference; select the matching imported versions or the versions approved for the session:

    | Integration | Reference version | Purpose |
    | --- | --- | --- |
    | List Tasks | 1.0.1 | Lists HITL tasks for the logged-in user |
    | UpdateTaskPayload | 1.0.1 | Updates a task payload |
    | Get Task Details | 1.0.2 | Retrieves details for a task |
    | Submit Task Action | 1.0.0 | Submits an action on a task |

4. Confirm the imported REST connections **HITL Tasks** (`HITL_TASKS`, Trigger and invoke) and **REST Connection** (Trigger) are present. Expect destination configuration to be required even though both connections and all four integrations were Configured/Active in the reference. Retain their identifiers so the imported integration references resolve.

5. Check that the archive includes the **List Tasks** UI app and the three supporting tools. Preserve its imported HTML and app configuration. A newly generated UI is not guaranteed to reproduce the reference inbox, detail, and action experience; use the approved app assets when restoring a missing tool in Task 13.

## Task 11: Configure HITL Tasks with the Invoice Project JWT Properties

1. In the **destination Invoice Processing-MCP GW** project, open the tested **`HITL_TASKS_JWT`** connection from Lab 1, Task 4 and the separate [HITL JWT setup lab](../setup-hitl-jwt/setup-hitl-jwt.md). Use this destination configuration as the source of connection properties. Do not copy the preproduction reference project's hostnames, token endpoint, certificate alias, or audience identifier into a new environment. The inspected OCW provider uses an OIC audience scope ending in `:443urn:opc:resource:consumer::all offline_access`; this is a valid environment-specific form and must not be replaced with `/process` solely to match a generic example. Confirm the destination scope in IAM as explained in Setup Task 7, Step 4.

2. Return to the imported approver project, select **Integration → Connections → HITL Tasks**, and configure its REST connection using the same destination values as `HITL_TASKS_JWT`:

    | Property | Destination value |
    | --- | --- |
    | Role | Preserve the imported Trigger and invoke role |
    | Connection type | REST API Base URL (`restUrl` in some editors) |
    | Connection URL | Same task-service URL as `HITL_TASKS_JWT`: `https://<process-automation-host>/process/api/v1` |
    | Security policy | OAuth using JWT User Assertion |
    | Access Token URI | Same destination identity-domain token endpoint: `https://<identity-domain-host>/oauth2/v1/token` |
    | JWT headers in json format | Upload the same approved destination JWT header JSON used for `HITL_TASKS_JWT` |
    | JWT payload in json format | Upload the same destination user-assertion payload JSON, with its authorized client, user, and audience |
    | JWT Private Key Alias | Exact matching private signing-key alias in this destination instance, as used by `HITL_TASKS_JWT` |
    | Optional security → Scope | Exact IAM-authorized destination task-service scope used by `HITL_TASKS_JWT`, plus `offline_access`; verify the OIC audience or `/process` form for this environment |
    | Access Token Request | Leave empty, matching the tested invoice connection |
    | Access type | Public gateway, matching the inspected pattern unless the destination requires another route |

    Use the destination alias with its exact case. The inspected source uses `oicIdcs`; the setup lab example uses `oicidcs`. Neither spelling should replace the actual alias installed in your destination. Importing a project does not install private signing keys or establish identity-domain certificate trust. Do not expose private keys or credentials in the workshop files.

3. On an assigned shared instance, use the instructor-approved destination connection properties. If using a shared connection override, verify its adapter and role are compatible: this imported connection has **Trigger and invoke** role, while the invoice JWT connection has **Invoke** role. Reusing the same properties does not require overriding it with an incompatible connection or renaming the imported connection.

4. Save if prompted, click **Test**, resolve errors, and **Save** again. Confirm **HITL Tasks** becomes **Configured**. Open **REST Connection**, verify its imported trigger security policy against the destination's authorized invocation configuration, Test, and Save until it is Configured. Retain the required trigger policy rather than weakening authentication to make a test pass.

5. Inspect the four imported integration mappings. Confirm all task-service invokes use the configured destination **HITL Tasks** connection. Retain any runtime **Security Properties → Subject** mapping that propagates the authorized user. Reusing a JWT configuration with a fixed test subject does not by itself prove per-user isolation; verify the asserted identity and task permissions in Task 14. Save only changes made in the destination project.

## Task 12: Create the HITL Approver Application Deployment Profile

1. In the destination approver project, select **Deploy → Create**. Create a deployment profile named **HITL Approver Application** and accept or enter a unique valid identifier. If the editor separates a version/name from Description, use **HITL Approver Application** as its descriptive label and record the generated profile identifier. The inspected source uses profile name/version `27.01`, identifier `27.01.0000`, and description **HITL Approver Application**; you do not need to reuse its version.

2. In **Integration**, select all four imported integrations and the intended versions listed in Task 10. Ensure their dependencies are valid and both connections are Configured. A deployment profile does not repair Draft connections or unresolved mappings.

3. In **Tools**, select the four project tools when available: **List Tasks**, **Submit Task Action**, **Get Task Details**, and **UpdateTaskPayload**. The inspected profile has **4 of 4 integrations** and **4 of 4 tools** selected. If tools are missing, complete Task 13, then return to this profile and include them before the final deployment. A generated app-callable action does not require a fifth project-tool card.

4. Save the profile, open its **Actions**, and select **Activate**. Review the selected resources and complete activation with the session's approved tracing level. Wait for completion and verify all four integrations show **Active**. If any activation fails, resolve the destination dependency and retry the affected profile operation; do not activate or modify the source project's profile.

## Task 13: Enable MCP and Configure the List Tasks UI App Tool

1. In the destination approver project, return to **Design → MCP**. Turn **Enable MCP server** On and save if prompted. The inspected release places both the server switch and tools on the **MCP** tab. On a release that uses the older layout, use **Edit details → Enable MCP server** and **AI Agents → Tools** instead. This enables the project provider; it is separate from an **MCP gateway → MCP servers** registration.

2. Copy the destination **Server URL** and record it as the HITL workspace provider endpoint:

    ```
    <copy>https://<destination-runtime-host>/mcp-server/v1/projects/<destination-approver-project-identifier>/mcp</copy>
    ```

    Use the actual imported identifier. Update the destination invoice project's **HITL Workspace MCP Server** endpoint in Lab 3 to this URL, then configure its JWT authentication, Test, and Save until Configured.

3. Under **MCP → Tools → View all**, inspect and reuse an imported **List Tasks** UI app tool. If missing, use **Tools → +** to create an integration-backed tool in this destination approver project, or use the active **List Tasks** integration's **Create agentic AI tool** action. Select the destination project and active List Tasks integration. Enter Name **List Tasks**, Identifier/MCP tool name **`LIST_TASKS`**, and Description **Lists HITL tasks for the logged in user**.

4. When creating the tool, enable **Expose as MCP App**, then click **Continue**. Review the app behavior and generated tools. Select the behavior that presents the task UI and registers its app-callable List Tasks operation; verify configuration exposes **`LIST_TASKS_ACTION`** as the app's generated action. Do not create a separate manually named integration tool to imitate that action. If the assigned release has no MCP App controls, use a compatible environment for this UI exercise; a normal tool does not reproduce an inbox UI.

5. In **Details**, verify **This tool is a MCP app** is On and normal synchronous invocation is retained with task-state tracking Off. In the inspected reference, **Guidelines** is empty and **Advertise MCP annotations** is Disabled. The disabled operation controls are not published annotations; do not infer an enforced security rule from their displayed defaults.

6. Match the reference **Parameters configuration**. All seven parameters are query parameters, Visible unchecked, Required unchecked, Constant unchecked, with no defaults or enum values shown:

    | Parameter | Data type |
    | --- | --- |
    | `offset` | Integer |
    | `businessKey` | String |
    | `limit` | Integer |
    | `priority` | String |
    | `workflowId` | String |
    | `taskId` | String |
    | `status` | String |

    Preserve the active integration's actual schema if it differs. These fields are hidden from model input in the reference; retain the imported app's supported filter and pagination handling rather than inventing fixed values.

7. Verify the three supporting integration tools exist and reference their matching active integrations: **Submit Task Action** (`SUBMIT_TASK_ACTION`), **Get Task Details** (`GET_TASK_DETAILS`), and **UpdateTaskPayload** (`UPDATETASKPAYLOAD`). If absent, create them as integration-backed tools in the approver project, using the imported request schemas and the integration descriptions in Task 10. Inspect existing tools before creating duplicates.

8. Open **List Tasks → MCP app → Configuration**. Verify **Tool visibility: Model** and that its `ui://` Resource URI references the destination project and `LIST_TASKS`. Under **Tools available to this app**, retain automatically registered `LIST_TASKS_ACTION`, then click **Add** and select each supporting tool. The completed list has four callable entries:

    | App-callable tool | Purpose |
    | --- | --- |
    | `LIST_TASKS_ACTION` | Retrieve the current user's tasks; generated app action |
    | `SUBMIT_TASK_ACTION` | Submit the selected task action |
    | `GET_TASK_DETAILS` | Retrieve the selected task's details |
    | `UPDATETASKPAYLOAD` | Update its supported payload fields |

9. Open **MCP app → Design (HTML code and preview)**. Retain the approved imported inbox HTML and use **Preview changes** to inspect it. If recreating a missing app, restore the approved HTML supplied with the archive or by its owner; generating a basic app from the List Tasks schema alone does not establish the reference's detail, update, and approval controls. Verify that its tool calls use the identifiers in Step 8 and contain no source-instance endpoints or personal test identities.

10. Under **Configuration → Content security policy**, review the app's resource domains. The inspected app allows `https://unpkg.com`, `https://fonts.googleapis.com`, `https://fonts.gstatic.com`, and `https://static.oracle.com`. Retain only domains required by the approved app and permitted in the destination. Save, confirm the UI app and supporting tools are Configured, and ensure all four tools are included in **HITL Approver Application** before completing or updating its deployment.

## Task 14: Verify the Destination Approver Provider

1. Confirm both connections are Configured, all four integrations are Active, and the deployment profile includes all four project tools. Confirm MCP remains enabled and its URL uses the destination host and project identifier.

2. Run MCP discovery through the configured destination **HITL Workspace MCP Server** registration. Record the actual catalog: the reference has four project-tool cards, while the List Tasks app also has its generated app-callable action. Check the five identifiers used in Lab 3 without creating duplicate project tools solely to match a discovery count.

3. In an MCP App-capable client connected through the intended gateway, request the assigned approver's inbox and verify the List Tasks UI loads. Use only synthetic tasks assigned to the test approver. Verify listing, pagination/filtering supported by the imported app, task details, authorized payload updates, and one permitted approval/rejection action. Record the task identifier and confirm the invoice project's task-status integration reports the resulting state.

4. Verify user identity propagation using the integration activity and the task service's authorized identity. A successful JWT connection test with a fixed subject is not sufficient. Confirm an authorized second test user sees only permitted tasks; resolve role, assignment, or Subject mapping issues before opening the exercise to learners. Previewing HTML alone does not prove runtime task access or action execution.

5. Record the destination project identifier, deployment profile, provider MCP URL, successful test outcomes, and actual tool identifiers for participant Lab 3. Keep private keys, JWT files containing identity details, and credentials in the approved instructor channel. The source reference project must remain unchanged.


## Task 15: Complete the Instructor Readiness Checks

1. Complete this checklist in the destination environment and record evidence for the session:

    | Check | Required evidence |
    | --- | --- |
    | Import order | Knowledge Base imported before Invoice Processing; consuming tool references the intended destination source |
    | Object Storage alignment | Actual bucket, lookup value, list/get/upload actions, and request mappings agree |
    | Knowledge Base connections | Required search and attachment triggers successfully tested and saved |
    | Knowledge Base integrations | Search and both ingestion routes Active; optional utilities handled deliberately |
    | Ingestion | Successful run or supported upload; expected policy document visible in the destination knowledge base |
    | Retrieval | Relevant policy text returned by integration and tool |
    | Invoice files | Participant directory contains the intended synthetic invoices and can be listed/read |
    | Invoice connections | REST, ERP, and HITL references Configured for the destination |
    | Invoice deployment | Seven integrations Active; selected workflow, form, and decision ready |
    | Tool catalog | Source references verified; generated invoice MCP App pair and all nine capabilities confirmed through MCP discovery |
    | Human approval | Assigned destination user completes a synthetic task and the response is retrieved |
    | ERP creation, if demonstrated | One authorized synthetic invoice produces the expected ERP result with a unique identifier |

2. Keep the readiness record limited to outcomes and resource references; distribute credentials through the approved training channel. Preserve source projects during troubleshooting. If a check fails, correct the destination configuration and repeat the affected test before releasing that exercise to learners.

3. Continue with [Instructor Preparation](../instructor-guide/instructor-guide.md) for MCP server/gateway policies, client role tests, and the full session rehearsal. The present lab covers the invoice and Knowledge Base projects plus the separate HITL approver provider, and refers to the existing setup lab for JWT provisioning.

## Acknowledgements

* **Author** - Subhani Italapuram, Technical Director, Partner Enablement, Oracle Integration
* **Last Updated By/Date** - Subhani Italapuram, Dec 2026
