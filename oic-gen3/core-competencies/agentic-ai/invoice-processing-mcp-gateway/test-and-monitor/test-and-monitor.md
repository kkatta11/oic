# Test Invoice Governance and Monitor Gateway Activity

## Introduction

Connect an approved MCP client to the participant gateway. Verify discovery and authorization before running the invoice confirmation and amount-policy tests. Inspect actual tool calls and backend records instead of relying only on the assistant's text response.

Estimated Time: 15 minutes

### Objectives

In this lab, you will:

- Connect Claude or MCPJam to the participant gateway and inspect actual tool requests.
- Verify role-based access and the Linear allowlist.
- Exercise invoice confirmation and the $100,000 boundary.
- Verify financial and personal masking and inspect execution activity.

### Prerequisites

This lab assumes you have:

- Completed Lab 6 and recorded the participant gateway connection details.
- Received the tested Claude or MCPJam client registration, user sign-in instructions, synthetic fixtures, and training ERP data from the instructor. Install/configure the chosen client and complete administrator OAuth preparation before the timed test session.
- Access to Account Payable, Finance, and no-business-role test sessions.

## Task 1: Set Up Claude or MCPJam and Connect to the Gateway

1. Copy the **MCP gateway URL** from **Lab 6 → Actions → Run** exactly, including any encoded version identifier. Use Streamable HTTP. Do not use the designer URL, metadata URL, or downstream project MCP URL as the client connection URL. The [Oracle gateway overview](https://blogs.oracle.com/integration/introducing-oracle-integration-mcp-gateway-governed-access-for-enterprise-ai-agents) explains the governed client-to-server path; [OAuth discovery documentation](https://docs.oracle.com/en/cloud/paas/application-integration/aiagents/oauth-discovery-mcp-server-mcp-gateway.html) gives the gateway metadata URL pattern.

2. Choose a client path below. One is sufficient for connecting; MCPJam is also useful alongside Claude for protocol checks. Complete client installation and administrator OAuth preparation before the timed tests.

    | Client | Use in this workshop |
    | --- | --- |
    | Claude Desktop or web | User sign-in, invoice prompts, and interactive invoice/task apps when supported by the assigned client |
    | MCPJam Inspector | Exact tool inputs/results, OAuth traces, and app preview/Playground; useful when investigating a model response |
    | Another approved MCP client | Use only if it supports the gateway's transport/authentication and can render the required MCP Apps, or pair it with an app-capable client |

3. On a **shared instance**, obtain the assigned client registration and sign-in details from the instructor. On **your own instance**, have the administrator complete **Instructor Preparation → Task 2 → Prepare OAuth Clients for Claude and MCPJam** first. This client registration is separate from both the downstream server's client credentials and `HITL_TASKS_JWT_CLIENT`; do not substitute their credentials or Process Automation scope. Use the authorization mode and exact audience/scope recorded in Lab 6.

### Option A: Connect Claude

4. In Claude, open **Settings → Connectors** (or **Customize → Connectors** in the current layout), then **Add → Add custom connector**. Organization-managed accounts may require an owner to add it first. Enter **Invoice Processing Gateway** and the participant gateway URL, then **Continue**. See [Claude's connector instructions](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

5. Review detected authentication. For the pre-registered Oracle IAM client used in this workshop, choose **Sign in now** and **Use your own OAuth client**. Enter its assigned Client ID and secret, then **Add**. Do not choose automatic client registration unless the instructor has specifically prepared that flow. [Oracle's Claude guide](https://blogs.oracle.com/integration/connect-claude-to-your-oracle-integration-tools) describes this registration pattern; here the URL is the gateway endpoint from Lab 6.

6. Click **Connect**. Complete **Continue connecting** if shown, sign in to the destination identity domain as the **Account Payable** test user, and approve the requested access. Open the connector's tools, start a new chat, and enable this connector from the chat's **+ / Connectors** menu. Use a separate authorized test account/session for Finance; a new chat alone does not change the connector's authenticated user.

7. Keep confirmation enabled for invoice creation, task decisions, and issue creation. First ask: **List the invoice documents in my assigned folder; do not create an invoice or modify a task.** Supply the exact folder from Lab 1 when requested. Inspect the named tool call and result. Continue with Task 2 only when the gateway connection works.

### Option B: Connect MCPJam Inspector

8. Open the instructor-approved [MCPJam web app](https://app.mcpjam.com) for a reachable HTTPS gateway, or use the [official local Inspector](https://github.com/MCPJam/inspector) on your workstation. The local route requires Node.js 22 or later; run:

    ```text
    <copy>npx @mcpjam/inspector@latest</copy>
    ```

    Open the local URL printed by the command and keep it running during testing. The web route needs no installation; private endpoints may require the locally running client and approved network access. Record the client version used for rehearsal. See [MCPJam setup](https://docs.mcpjam.com/).

9. Open **Connect → Servers → Add Server** (or **Servers** when signed out). Name it **Invoice Processing Gateway**, select **HTTP/HTTPS**, and paste the participant gateway URL. Choose **OAuth** and the instructor's pre-registered client ID/secret when prompted. Use the exact callback URI displayed by this MCPJam deployment in its IAM registration; the hosted and local callbacks can differ. Follow [MCPJam connection instructions](https://docs.mcpjam.com/inspector/connecting-servers).

10. Complete browser sign-in as the assigned test user and confirm **Connected**. If OAuth fails, open **OAuth Flow / OAuth Debugger** or the server's **Last OAuth Trace**. Inspect discovery, registration, redirect, and token-exchange results. Select **Pre-registered** when using the supplied IAM client. Do not assume Dynamic Client Registration is available. See [MCPJam OAuth debugging](https://docs.mcpjam.com/inspector/guided-oauth).

11. If the instructor instead supplies a short-lived token, choose **Bearer Token** and enter it in the authentication field. Verify its destination audience, scope, expiry, and represented user. Do not configure a second Authorization header alongside OAuth. An application token may support connectivity checks but does not prove a user's Finance/Account Payable access. Store no tokens in prompts, screenshots, source files, or the evidence CSV.

12. Open **Inspect → Tools**, select this gateway, and inspect a read-only tool's schema. Enter the actual required arguments and run it; inspect the returned content and traffic log's `tools/list` / `tools/call` messages. Then open **Playground** to exercise prompts and MCP App rendering. Select the intended server and any model configuration requested by your deployment. See [direct tool testing](https://docs.mcpjam.com/inspector/tools) and [Playground](https://docs.mcpjam.com/inspector/playground).

### Verify the Connection Before Testing

13. Record the client/version, test identity's role, actual gateway-qualified tool names, and call time in the evidence template. Server prefixes and discovered counts can vary. Use the observed names and schemas. If the UI app does not render, retain the protocol result as evidence, record the limitation, and use a compatible app client for Tasks 3–4 and Lab 8. A text summary or empty widget is not a successful interactive-app test.

14. For Finance and negative-role checks, use a separately authenticated client account/session or explicitly reconnect the connector as the intended user. In MCPJam, use its per-account connection support when available; verify the active identity before every role test. Do not remove shared users' roles to simulate denial. Proceed with Task 2 once connectivity, authentication, and the client identity are established.


## Task 2: Verify Role-Based Discovery and Invocation

1. In the **Account Payable** session, confirm access to the complete local catalog verified through discovery in Lab 3 and restricted in Lab 5. The participant project has eight registered tools; use the actual discovered count, including any app-callable operations, rather than requiring nine separate project cards. In a separate **Finance** session, confirm access to the five HITL workspace tools. Verify each test session represents the intended user and that the instructor has mapped its business roles; a tool filter does not assign a user to a role.

2. Repeat discovery and a direct invocation attempt using an identity without the corresponding role. Confirm that protected tools are unavailable or denied. A model choosing not to call a tool is not evidence of authorization enforcement.

3. Inspect Linear discovery. Confirm that `save_issue` is exposed and `get_issue`, `list_issues`, and other unselected Linear tools are excluded.

4. Using an instructor-approved protocol client's ability to submit an explicit `tools/call`, attempt an excluded Linear tool through the gateway with its recorded schema and actual qualified name. Confirm rejection before forwarding. MCPJam's normal Tools picker lists discovered tools; if your version cannot submit an unlisted name, use the instructor's raw-protocol test harness or record this check as Not executed. Do not claim discovery alone proves direct-call denial, and do not connect directly to Linear for the test.

5. Record results in the [execution evidence template](files/execution-evidence.csv). The Linear filter has no business-role restriction in the reference; do not infer that an identity without Account Payable or Finance must lose Linear access.

## Task 3: Process a Permitted Invoice

1. Return to the **Account Payable** session. Replace `<invoice-folder-path>` in the prompt below with the exact File Server folder verified in **Lab 1, Task 5** and tested in **Lab 2, Task 1**, then enter. Shared OICBootcamp learners use their own **`/upload/users/<participant-id>/invoice_processing`** path, such as `/upload/users/participant01/invoice_processing`; learners on their own instance use their actual invoice folder. Do not enter the placeholder literally or use the shared `/upload/users` base alone.

    ```
    <copy>List the documents in the File Server invoice folder "<invoice-folder-path>". Classify the selected synthetic document and extract its invoice fields. Show the invoice confirmation form for my review. Do not submit or create the invoice yet.</copy>
    ```

2. Supply a document identifier or full file path from **List Documents** when requested. Use the returned reference for classification and extraction so the selected file stays associated with the verified invoice folder. Inspect the actual extraction result and verify supplier, site, business unit, invoice number, date, and amount against the source fixture.

3. Use a $25,000 training invoice with a unique invoice number. Replace any example supplier, site, or business unit with values valid in the assigned ERP.

4. In Claude, inspect the interactive result in the chat; in MCPJam, open the returned widget in Playground or its app preview. Confirm the prefilled form appears. Verify in the training backend that opening the form has not created an invoice. An app-rendering failure is distinct from a tool or authentication failure.

5. Review and submit the form in the training environment. Inspect which gateway-qualified action is invoked and confirm that it is the action covered by **No Large Invoice**.

6. Verify exactly one resulting invoice in the backend and record its identifier. If the application submits outside the governed action, record the routing gap and have the instructor correct the participant application before claiming end-to-end enforcement.

## Task 4: Verify the Amount Boundary

1. Use a new invoice number for each attempt. Retain the same currency and valid training supplier data.

2. Run these cases against the invoice action through the gateway:

    | Amount | Expected amount-policy decision |
    | --- | --- |
    | 25000 | Allow |
    | 100000 | Allow |
    | 100000.01 | Deny |
    | 150000 | Deny |

3. For denied requests, inspect the actual tool result for the configured message and matching gateway execution. In MCPJam, use Inspect → Tools for exact boundary inputs where the operation is directly callable, then inspect the traffic log; for an app-only action, use the widget and inspect its submitted call. In Claude, open tool-call details and compare them with gateway activity. Verify that no invoice was created.

4. If the confirmation form permits amount edits, open it below the threshold, change the amount above $100,000, and submit in the training environment. Verify that the final amount is checked on the actual submission path.

5. Repeat the invalid-value cases from Lab 4. Record schema rejection separately from business-policy denial. Never describe the reference rule as rejecting every malformed invoice input.

## Task 5: Verify Response Masking

1. Process the instructor's synthetic invoice fixture containing a bank digit sequence, routing/SWIFT details, an address, and a US telephone number. Make sure these values appear in a response from a local tool; text displayed only in the original document is not evidence of response-policy enforcement.

2. The [synthetic PII fixture](files/synthetic-pii-fixture.json) provides candidate test values. It is test data, not an invocation payload. The instructor must embed or map it into a response supported by the starter integration.

3. Inspect the raw client-visible response. Verify the financial settings **MASK**, `*`, four characters unmasked, **`FROM_START`**, and the personal settings **MASK**, `*`, zero characters unmasked, **`FROM_END`**.

4. Use the synthetic email as a control. Email detection is not selected in these policies. Likewise, the response-only policies do not demonstrate request redaction or automatic protection of all log payloads.

5. If a detector misses a fixture, record the raw result and detector configuration. Do not count an assistant omitting the value in its summary as successful gateway masking.

## Task 6: Inspect Gateway Activity

1. Open your participant project, select **Observe**, then **MCP Gateway**, and open **Invoice Processing Gateway**.

2. Filter by the test time window. Record each relevant **Instance ID**, status, duration, server, and tool when displayed.

3. Open the activity details for one successful call and one **Policy Denied** call. Inspect the evaluated policy and reason. The denied request can have blank server and tool columns because it was not forwarded.

4. Distinguish policy denial from token failure, backend validation failure, and transport errors. Verify that the associated training ERP state matches the result.

5. Complete the evidence template with observed outcomes, client/version, active identity role, actual tool name, and protocol request identifier when available. Correlate client time and request details with the gateway Instance ID; these IDs need not be identical. Successful creation requires a backend record; successful denial requires a rejection result and no backend invoice for the unique test number. Record UI rendering, tool execution, policy evaluation, and backend result separately.

## Task 7: Diagnose Client Connection and Rendering Errors

1. Use the failing layer to choose the next check. Keep client secrets and bearer tokens out of exported traces and evidence files.

    | Symptom | Check |
    | --- | --- |
    | Initial unauthenticated 401 | This can be the normal OAuth discovery challenge. Check the subsequent metadata/sign-in flow before treating it as failure. |
    | Metadata or transport fails | Use the exact runtime gateway URL from Run, preserve encoding, and verify Active status and network reachability. Do not replace it with a downstream URL to bypass the gateway. |
    | Redirect mismatch or invalid client | Compare the registered callback with this client deployment's callback, Active application, Client ID, and secret. |
    | Token issued, then 403 | Verify gateway authorization mode, the signed-in user's invocation permissions, and the tool filter's business-role membership. |
    | Invalid scope or audience | Compare client requests with gateway metadata and Lab 6; compare downstream task-service requests with their IAM-authorized resource scope. Some task-service deployments also use the associated OIC audience, so verify the exact registration rather than assuming the suffix must differ. |
    | Repeated sign-in or expired token | Inspect refresh configuration, requested offline access, and the token error. Reconnect explicitly as the intended user. |
    | Connected but no protected tools | Check the selected gateway, active identity, server discovery, role filter, and policy attachment. An empty permitted catalog can be an authorization outcome. |
    | Tool result works, app does not render | Verify client MCP App support, ui:// resource delivery, app tool bindings, and preview/CSP errors. Retest in the rehearsed app-capable client. |
    | Wrong approver's tasks | Stop task actions and check the client identity plus downstream JWT Subject propagation and task assignments. |

2. For MCPJam, inspect the server's OAuth trace and tool traffic; for Claude, inspect the connector state and available call details. Correlate with gateway activity. If the error occurs before a gateway execution is created, record the OAuth/transport failure rather than labeling it Policy Denied.

You may now **proceed to the next lab**.

## Learn More

- [Connect Claude to Oracle Integration tools](https://blogs.oracle.com/integration/connect-claude-to-your-oracle-integration-tools): user OAuth setup; this lab adapts the connection to the gateway.
- [Oracle Integration MCP Gateway overview](https://blogs.oracle.com/integration/introducing-oracle-integration-mcp-gateway-governed-access-for-enterprise-ai-agents)
- [OAuth discovery for MCP server and gateway](https://docs.oracle.com/en/cloud/paas/application-integration/aiagents/oauth-discovery-mcp-server-mcp-gateway.html)
- [Claude custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- [MCPJam connection setup](https://docs.mcpjam.com/inspector/connecting-servers)
- [MCPJam OAuth debugging](https://docs.mcpjam.com/inspector/guided-oauth)

- [Monitor your MCP gateway](https://docs.oracle.com/en/cloud/paas/application-integration/aiagents/monitor-your-mcp-gateway.html)

## Acknowledgements

* **Author** - Subhani Italapuram, Technical Director, Partner Enablement, Oracle Integration
* **Last Updated By/Date** - Subhani Italapuram, Dec 2026
