# Register Invoice Integrations as Agentic AI Tools

## Introduction

Register the participant integrations as tools, create the invoice confirmation tool using **Expose as MCP App**, and enable the project's MCP endpoint. The completed project contains eight registered tools, including Create Invoice and knowledge-base search.

Estimated Time: 10 minutes

### Objectives

In this lab, you will:

- Confirm all imported integrations are active and register tools with clear descriptions.
- Create the invoice MCP App and verify the eight registered tools.
- Enable the project MCP server and record its endpoint.

### Prerequisites

This lab assumes you have:

- Completed Lab 1: every imported connection has been configured, successfully tested, and saved, and all seven integrations have been activated together through the deployment profile and show Active.
- An active **Create Invoice** integration and a product version with **Expose as MCP App** available. Task 3 creates the invoice MCP App from this integration; reuse an existing correctly configured MCP App if it was supplied with your project.
- A configured, populated Knowledge Base project and an active **KnowledgeBaseSearch** integration, prepared by the instructor.

## Task 1: Confirm Activation and Test an Integration

1. Open **Integration → Integrations** in your participant project.

2. Confirm that all seven integrations from Lab 1 show **Active**. Immediately after import they were Draft; the connections had to be configured, tested, and saved before you created and activated the deployment profile. If any integration is not Active, review Lab 1 Tasks 7 and 8, correct the profile or activation error, and confirm all seven are included and active before proceeding.

3. Open **Actions → Run** for **List Documents** and use the exact File Server invoice folder path recorded in **Lab 1, Task 5**. On the shared OICBootcamp instance, use **`/upload/users/<participant-id>/invoice_processing`**, replacing `<participant-id>` with your assigned identifier; for example, `/upload/users/participant01/invoice_processing`. On your own instance, use the actual folder where you uploaded the invoice files. If the integration accepts a folder in its request, enter that path in the actual directory/folder field defined by its schema. If it uses a configured path instead, confirm that configuration points to the recorded folder; do not invent an extra request field. Run this read-only baseline test and verify that the returned filenames match the synthetic invoices stored there. Keep a returned document identifier or full file path for classification and extraction. If no files are returned, recheck the folder, file presence, and access permissions.

4. Inspect each remaining integration's request and response schema before preparing its test data. Register tools only after confirming their underlying integrations are active.

## Task 2: Register Integration Tools

1. Select **AI Agents**. Under **Tools**, click **+** and create a tool from an integration. If a tool is already supplied by the starter project, inspect and reuse it rather than creating a duplicate.

2. Register or verify the integration-backed tools. Use the actual identifiers displayed in your environment.

    | Reference identifier | Tool description |
    | --- | --- |
    | `LIST_DOCUMENTS` | Returns documents from the verified File Server invoice folder recorded in Lab 1 |
    | `CLASSIFY_DOCUMENT` | Classifies a supplied document as invoice, receipt, or another type |
    | `EXTRACT_INVOICE_DATA` | Extracts invoice information from a supplied document |
    | `APPROVAL_ROUTING` | Returns an approval assignment after approval has been determined necessary |
    | `HITL___REQUES_APPROV` | Creates a human approval task and returns its task identifier |
    | `HITL___GET_TASK_STATU` | Retrieves the status and response for the returned task identifier |

3. Review every required input, output, and side effect. Preserve the task identifier between the request-approval and get-status tools.

4. Create the cross-project **KnowledgeBaseSearch** tool in your participant **Invoice Processing-MCP GW** project. Stay in this invoice project and select **AI Agents → Tools → +**. If a correctly bound KnowledgeBaseSearch tool already exists, open it and verify the following settings instead of creating a duplicate.

5. In **Create tool**, select **Integration** for **Type**. The **Project** field initially contains the current invoice project. **Clear/remove this existing project selection from the field**, then search for **Knowledge Base** and select the imported **Invoice Processing Knowledge Base** project, identifier `INVOICE_PROCESSI_KNOWLEDG_BASE`, or your assigned participant copy. This clears only the selector value; do not delete either project. The search integration belongs to a different project, so leaving the invoice project selected will not show the intended integration.

6. In **Integration**, search for and select the active **KnowledgeBaseSearch** integration from the selected Knowledge Base project. If it is unavailable, confirm that the Knowledge Base project was imported first and that its connections and KnowledgeBaseSearch integration are ready. Have the instructor resolve access or sharing requirements before continuing.

7. Complete the tool fields:

    | Field | Value |
    | --- | --- |
    | Type | Integration |
    | Project (source integration) | Invoice Processing Knowledge Base, or the assigned copy |
    | Integration | KnowledgeBaseSearch, assigned active version |
    | Name | KnowledgeBaseSearch |
    | Identifier | `KNOWLEDGEBASESEARCH` |
    | Description | Integration used to perform searches: Semantic; Hybrid; or Text against a Knowledge Base. This integration can also be leveraged as an Agentic tool to implement RAG related functionality. |

    The selected Project identifies the integration's source. The new tool is created in the participant invoice project from which you opened **Create tool**.

8. Click **Create**. In the tool details, retain the Description above and enter the same text in **Guidelines** to match the inspected reference tool.

9. Under **Parameters configuration**, reproduce these inspected settings. All four parameters are body parameters, with Visible checked, Required and Constant unchecked, and no Default or Enum values set:

    | Parameter | Data type | Visible | Required | Constant |
    | --- | --- | --- | --- | --- |
    | `SemanticSearchQuery` | String | Yes | No | No |
    | `TextSearchQuery` | String | Yes | No | No |
    | `maxResults` | Number | Yes | No | No |
    | `augmentResponseWithSurroundingTextChunksCount` | Number | Yes | No | No |

10. Click **Save** and return to the participant invoice project's **AI Agents → Tools** list. Confirm **KnowledgeBaseSearch** shows **Configured** and identifier `KNOWLEDGEBASESEARCH`. Keep its cross-project reference pointing to the Knowledge Base project's active integration.

11. Confirm the underlying knowledge base contains the invoice policy document. When the MCP server is enabled in Task 4, verify discovery includes `KNOWLEDGEBASESEARCH`; test the tool through the gateway in Lab 7 with an explicit policy question and result limit. For example, ask for invoice approval rules with `maxResults` set to `3` and `augmentResponseWithSurroundingTextChunksCount` set to `0`, placing values in the actual request schema. A Configured tool with an empty knowledge base cannot return the policy evidence needed for the exercise.

## Task 3: Create and Verify the Invoice MCP App

1. First check **AI Agents → Tools** for an existing **Create Invoice** MCP App. If it is already configured for the selected integration, inspect and reuse it. If absent, open your participant project, select **Integration**, locate the **Active Create Invoice** integration, open its **Actions** menu, and select **Create agentic AI tool**.

2. In the creation panel, verify the selected integration and complete these fields. Use the following values for your participant project.

    | Field | Value |
    | --- | --- |
    | Project | Your participant Invoice Processing-MCP GW project |
    | Integration | Create Invoice, version 1.0.0 or the assigned active version |
    | Name | Create Invoice |
    | MCP tool name | `CREATE_INVOICE` |
    | Identifier | `CREATE_INVOICE` |
    | Description | Creates an invoice from extracted invoice data. |

3. Scroll down and turn **Expose as MCP App** **On**, then click **Continue**. Choose **Submits a form then shows a result** for the app behavior. This choice presents the invoice fields for user review and runs the integration after form submission. The alternative **Shows a result** runs the tool before displaying its output and does not reproduce this confirmation-first flow.

4. Verify that the tool being created is **Create Invoice**, with identifier `CREATE_INVOICE`, and that it uses the selected active integration. Count this as one registered project tool. Do not create an additional action tool to complete the eight-tool list below.

    If the app configuration displays a generated `ui://` resource, retain its participant-project reference rather than copying the source project's URI.

5. Click **Create** to finish the creation panel and open the new tool's details. Verify that the tool is an **MCP app**. Use normal synchronous invocation; the optional task-state switch remains Off. A form-submission UI does not require enabling MCP task-state tracking.

6. Under **Tool behavior**, enable **Advertise MCP annotations** and configure these settings:

    | Setting | Value |
    | --- | --- |
    | Advertise MCP annotations | Enabled |
    | Operation type | Destructive |
    | Idempotent | Unchecked |
    | Open-world | Checked |

    These settings describe behavior to the MCP client. They do not enforce the invoice amount policy or replace the user's form submission.

7. Review **Parameters configuration**. Configure these six body parameters with Visible checked, Required and Constant unchecked, and no Default or Enum values:

    | Parameter | Data type |
    | --- | --- |
    | `InvoiceNumber` | String |
    | `InvoiceAmount` | Number |
    | `InvoiceDate` | String |
    | `BusinessUnit` | String |
    | `VendorName` | String |
    | `VendorSite` | String |

    Match the active integration's actual schema if your imported version differs. Keep the amount numeric for the later business policy. Leaving Required unchecked does not remove ERP input requirements; provide valid values for the assigned ERP when testing.

8. Open the tool's MCP App editor/preview. Inspect the generated HTML and the **Create Invoice** form. Confirm the invoice fields appear in the preview and that the app is associated with the selected integration. Use **Preview changes** after any permitted UI edits. Keep the generated app as the baseline; custom HTML authoring and **Download authoring skill** are optional and are not required to generate the form.

9. Save any tool changes and confirm the Create Invoice MCP App is Configured. In an MCP App-capable client, verify that opening the form alone does not create an ERP invoice; reserve actual synthetic invoice submission for Lab 7. When the gateway is configured, verify the actual execution route and its policy binding through MCP discovery and monitoring before submitting an invoice.

10. Verify the **KNOWLEDGEBASESEARCH** tool created in Task 2, Steps 4–11. Its source must be the active **KnowledgeBaseSearch** integration in the separate **Invoice Processing Knowledge Base** project imported before the invoice project in Lab 1. If missing, return to Task 2 and create it by clearing the default invoice-project selection and selecting the Knowledge Base project. Confirm the destination knowledge base contains the policy document.

11. Return to **AI Agents → Tools → View all** and confirm the following **eight registered tools**. If identifiers differ, record the mapping. In Task 4, verify what the enabled MCP server exposes before configuring later policies.

    | Reference tool |
    | --- |
    | `CREATE_INVOICE` |
    | KNOWLEDGEBASESEARCH |
    | `APPROVAL_ROUTING` |
    | `EXTRACT_INVOICE_DATA` |
    | `LIST_DOCUMENTS` |
    | `HITL___GET_TASK_STATU` |
    | `CLASSIFY_DOCUMENT` |
    | `HITL___REQUES_APPROV` |

    > **Note:** If **Expose as MCP App** or the form-submission behavior is unavailable, have the instructor verify that the assigned instance supports MCP Apps. Resolve missing knowledge-base references or invoice integration bindings before proceeding. Importing integrations alone does not create the eight-tool catalog; complete the tool registration and MCP App steps above.

## Task 4: Enable the Project MCP Server

1. Open the project's **Edit details** panel.

2. Select **Enable MCP server** and save the project details.

3. Copy the project MCP URL. It follows this pattern:

    ```
    <copy>https://<integration-runtime-host>/mcp-server/v1/projects/<participant-project-identifier>/mcp</copy>
    ```

4. Record this as the **Local MCP Server endpoint**. In Lab 3, the gateway registers this downstream endpoint. In Lab 7, the MCP client uses the separate gateway endpoint.

5. Confirm that the project contains the **eight tools** listed in Task 3. Refresh MCP discovery and record the actual identifiers exposed by this instance. Use those verified identifiers for subsequent policy bindings; do not add another project tool solely to match an example name.

You may now **proceed to the next lab**.

## Learn More

- [Oracle Integration projects as MCP servers](https://docs.oracle.com/en/cloud/paas/application-integration/aiagents/faqs-projects-mcp-servers.html)

## Acknowledgements

* **Author** - Subhani Italapuram, Technical Director, Partner Enablement, Oracle Integration
* **Last Updated By/Date** - Subhani Italapuram, Dec 2026
