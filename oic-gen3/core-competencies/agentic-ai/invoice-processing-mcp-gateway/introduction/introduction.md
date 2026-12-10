# Govern Invoice Processing with Oracle Integration MCP Gateway

## Introduction

An accounts payable assistant needs enterprise tools to locate documents, extract invoice details, request approval, and prepare invoices for creation. Oracle Integration MCP Gateway provides a common endpoint where you control tool access, evaluate business rules, mask sensitive responses, and inspect execution activity.

In this workshop, you build the invoice-processing gateway configuration demonstrated by **Invoice Processing-MCP GW** in your own training project. The gateway manages three MCP servers:

- **Local MCP Server** provides invoice-processing and knowledge-base tools.
- **HITL Workspace MCP Server** provides tools for an approver's human-task workspace.
- **Linear** provides an external issue-management tool.

![Invoice assistant and finance approver connect through one gateway to local invoice tools, a human-task workspace, and Linear](images/invoice-processing-architecture.png " ")

Estimated Workshop Time: 1 hour 30 minutes

Allow an additional 45 minutes for the separate [HITL JWT setup lab](../setup-hitl-jwt/setup-hitl-jwt.md) when the JWT client and signing key are not already provisioned. Complete Lab 1, Task 1 to prepare your participant project, then complete that setup before Lab 1, Task 4.

### Objectives

In this workshop, you will:

- Configure connections and register invoice integrations as tools.
- Register MCP servers using client credentials, JWT user assertion, and API-key authentication.
- Restrict local tools to **Account Payable** and workspace tools to **Finance**.
- Expose only `save_issue` from the Linear server.
- Deny invoice actions above $100,000 and mask selected financial and personal data.
- Activate a gateway, test the invoice confirmation and approval paths, and inspect activity.

### Prerequisites

This workshop assumes you have:

- An Oracle Integration instance with MCP Gateway, agentic AI tools, and the required human-task capabilities enabled.
- Permission to configure and activate resources in an assigned training project.
- A participant copy of **Invoice Processing-MCP GW**. On your assigned shared OICBootcamp instance, locate and clone **Invoice Processing-MCP GW** from **Projects**. On your own instance, download and import the [Invoice Processing Knowledge Base project archive](https://objectstorage.us-phoenix-1.oraclecloud.com/p/GblUg7ZOAEVAvwHJMlI9QKyfUKldJg7iLLnXIwcDffg3LkCivCH7rXYYMik9x3Cj/n/oicpm/b/oiclivelabs/o/MCP%20Gateway/INVOICE_PROCESSI_KNOWLEDG_BASE.car) **first**, then the [Invoice Processing-MCP GW project archive](https://objectstorage.us-phoenix-1.oraclecloud.com/p/K525LiwYUHLFoLeVjLk1LPyp5q-AeiqeZC3dSIZm6Cr3RuJiMFWUiXWu0Z61yGeQ/n/oicpm/b/oiclivelabs/o/MCP%20Gateway/LRN2_INVO_PROC___KEYN_LV.car) **second**, preserving the Knowledge Base project dependency. Lab 1 provides both setup paths; credentials are supplied separately.
- ERP connectivity: on the shared OICBootcamp instance, use the ERP connection shared by **OIC3BOOTCAMP**; on your own instance, configure and test your own ERP connection details. You also need synthetic documents in File Server, Document Understanding access, and the decision and human-task resources used by the starter integrations. Shared-instance learners create their own **`/upload/users/<participant-id>/invoice_processing`** directory and upload the synthetic invoice files there, unless explicitly instructed otherwise. Learners using their own instance create an appropriate folder and upload the files there. Record the full File Server invoice folder path following **Lab 1, Task 5**, and use it consistently in the integration configuration and tests.
- A provisioned HITL workspace provider with the five tools listed in Lab 3.
- An active Create Invoice integration and an instance that supports **Expose as MCP App**. Lab 2, Task 3 creates the invoice review form and its generated action pair. The separate knowledge base must also contain the invoice policy document before testing the nine-tool MCP catalog.
- A confidential application for local-server authentication, a configured JWT signing-key alias and identity-provider trust for the workspace provider, and an assigned Linear test workspace and API key.
- A compartment and service permissions for PII detection.
- Test identities with **Account Payable**, **Finance**, and neither business role, mapped by the instructor to the identities presented to the gateway.
- Claude Desktop/web, MCPJam Inspector, or another approved MCP client supporting Streamable HTTP and the required MCP Apps. Complete client installation and OAuth registration before the timed labs; Lab 7, Task 1 gives both client setup paths. Protocol-only testing does not establish that invoice and task UIs render correctly.

> **Note:** Treat **Invoice Processing-MCP GW** as a read-only reference. All configuration, activation, invocation, and cleanup steps in this workshop apply to your participant project and assigned training systems. Do not change or run tools against the reference project.

## Task 1: Review the Workshop Flow

1. Complete the labs in order.

    | Lab | What you build | Time |
    | --- | --- | --- |
    | Lab 1 | Configure and test connections; create a profile and activate all seven integrations together | 10 minutes |
    | Lab 2 | Verify active integrations, build the tool catalog, and enable project MCP access | 10 minutes |
    | Lab 3 | Local, HITL workspace, and Linear server registrations | 15 minutes |
    | Lab 4 | Invoice amount business policy | 10 minutes |
    | Lab 5 | Three tool filters and two PII policies | 10 minutes |
    | Lab 6 | Invoice Processing Gateway and policy pipelines | 10 minutes |
    | Lab 7 | Client discovery, policy tests, and execution evidence | 15 minutes |
    | Lab 8 | Human approval round trip and Linear exception issue | 10 minutes |

2. Review the completed reference configuration.

    | Reference asset | Inspected configuration |
    | --- | --- |
    | Invoice Processing Gateway | Active, version 1.0.0 |
    | Local MCP Server | Configured; nine discovered tools |
    | HITL Workspace MCP Server | Configured; five discovered tools |
    | Linear | Configured; 59 tools discovered at reference review |
    | Salesforce | Draft; not selected in the gateway |
    | Security policies | Three tool filters and two PII policies |
    | Business policy | No Large Invoice, targeting `CREATE_INVOICE_ACTION` |

3. Distinguish an inspected configuration from a successful runtime test. In the remaining labs, collect execution evidence from your participant environment rather than treating **Configured** or **Active** as proof that a call succeeded.

You may now **proceed to the next lab**.

## Learn More

- [Oracle Integration MCP Gateway](https://docs.oracle.com/en/cloud/paas/application-integration/aiagents/secure-mcp-servers-mcp-gateway.html)
- [Govern Every Agent webcast](https://videohub.oracle.com/media/Govern%20Every%20Agent%3A%20Building%20Trusted%20AI%20Solutions%20with%20the%20Oracle%20Integration%20MCP%20Gateway%20%E2%80%93%20Community%20Webcast%20November%202026/1_lmva01jn/214384793). Begin at approximately 05:00 for the concepts and demonstration.

## Acknowledgements

* **Author** - Subhani Italapuram, Technical Director, Partner Enablement, Oracle Integration
* **Last Updated By/Date** - Subhani Italapuram, Dec 2026
