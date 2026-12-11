# Set Up JWT Authentication for Human Tasks

## Introduction

Configure the trust that allows the `HITL_TASKS_JWT` REST connection to call Process Automation on behalf of an authorized user. You will create the `HITL_TASKS_JWT_CLIENT` confidential application, generate a matching certificate and private key, import each into the appropriate service, prepare the JWT JSON files, and test the connection.

Complete this setup when your environment does not already have an instructor-managed HITL connection. First clone or import your participant project using **Lab 1, Task 1**. Complete this setup before continuing with **Lab 1, Task 4**. The setup adds approximately 45 minutes to the eight main labs.

Task 9 additionally covers provisioning or reusing the **Human in the loop — AI chat client | Check your inbox and approve tasks** recipe, which supplies the separate approver inbox MCP app. Recipe provisioning is an instructor/administrator activity in the assigned destination environment and may require additional time. Shared-instance learners use the provider already prepared by their instructor.

Estimated Time: 45 minutes

### Objectives

In this setup lab, you will:

- Find an existing JWT private-key alias or create a new signing key.
- Create and activate a trusted IAM confidential application.
- Establish certificate trust and authorize the Process Automation scope.
- Create the JWT header and payload files for your environment.
- Configure, test, and save the human-task connection.
- Reuse the assigned HITL inbox provider or provision the AI chat client recipe in your own environment.

### Prerequisites

This lab assumes you have:

- A participant copy of **Invoice Processing-MCP GW**, prepared in [Lab 1](../configure-connections/configure-connections.md).
- The target Process Automation base URL and access to its identity domain. The OIC designer and target service can use different identity domains; configure the domain that issues tokens for the target service.
- An administrator who can create IAM applications and import certificates, and permission to manage certificates in your assigned OIC instance.
- An assigned task user with access to the relevant Process Automation task APIs and workflows.
- OpenSSL available on your workstation. Run `openssl version` to check. If missing, use your organization's approved installation method and open a new terminal after installation.

## Task 1: Find the JWT Private Key Alias and Record Your Settings

1. On a shared training instance, first ask your instructor whether the HITL connection and signing key are already provisioned. If so, use the approved shared connection or participant override and verify its readiness. Keep shared keys, applications, and reference projects unchanged. Complete Tasks 2 through 6 only when you are responsible for provisioning your own setup.

2. In the OIC instance where your connection will run, select **Settings → Certificates**. Find the entry assigned to your connection. Verify **Type: Signing key** (the table may show `SIGNKEY`), **Category: Private**, and a configured status. Copy its **Alias name** exactly into your worksheet. This is the value for **JWT Private Key Alias**; it is not the connection name or OAuth Client ID.

3. If no suitable private signing key exists in this instance, create one using Task 2 and upload it using Task 5. A project import does not provision this instance-level key. Do not select a public-only or SSL trust certificate as the private signing key.

4. Record these values for your assigned environment. The examples below use `oicidcs` for both aliases to make them easy to reconcile. On a shared instance, use a unique instructor-approved alias, such as `oicidcs-p01`.

    | Setting | Value to record |
    | --- | --- |
    | Participant project | Invoice Processing-MCP GW with your participant suffix |
    | Process Automation origin | `https://<process-automation-host>` |
    | Task REST base URL | `https://<process-automation-host>/process/api/v1` |
    | Token endpoint | `https://<identity-domain-host>/oauth2/v1/token` |
    | Confidential application | `HITL_TASKS_JWT_CLIENT`, with a unique suffix if needed |
    | OAuth Client ID | Copy from your application after creation |
    | Asserted username | Exact username in the target identity domain |
    | IAM certificate alias and JWT `kid` | `oicidcs`, or your assigned alias |
    | OIC private signing-key alias | `oicidcs`, or your assigned alias |
    | Authorized resource scope | Exact IAM scope accepted by the destination task service: the OCW reference uses an OIC audience scope ending in `urn:opc:resource:consumer::all`; other deployments may use `/process` |
    | JWT audience | Value accepted by your target identity domain; the workshop setup uses `https://identity.oraclecloud.com/` |

5. Record **two separate alias values**, even when you choose the same spelling for both. An alias is a name used to find a certificate or key in a particular system; matching names do not prove that the cryptographic keys match.

    | Alias/reference | Where to configure or find it | What to put there | Purpose |
    | --- | --- | --- | --- |
    | IAM public-certificate alias | Target identity domain → Integrated applications → your JWT client → OAuth configuration → Trusted client certificate; see Task 3, Step 4 | Assigned alias for `oicidcs-public.crt`, for example `oicidcs` | Registers the public certificate used to verify assertions from this trusted client |
    | IAM trusted-partner certificate entry | Same identity domain → Security → Trusted partner certificates; see Task 3, Steps 8–13 | Import the matching public certificate, using the same IAM alias in this lab; DER and PEM are encodings of the same certificate | Establishes the matching public-certificate trust required by this setup |
    | JWT header `kid` | JWT header JSON uploaded in the connection's **JWT headers in json format** field; see Task 6 | Exact IAM public-certificate alias, for example `"kid": "oicidcs"` | Tells IAM which registered public key to use to verify the JWT signature |
    | OIC private signing-key alias | **OIC → Settings → Certificates**, entry with Type Signing key and Category Private; see Task 5 | Alias under which `oicidcs-private.pem` was uploaded, for example `oicidcs` | Names the private key stored in this integration instance |
    | Connection's JWT Private Key Alias | **`HITL_TASKS_JWT` → Security → JWT Private Key Alias**; see Task 7 | Exact alias from the OIC private signing-key entry above | Tells OIC which private key to use when signing the assertion |

    **How the two values are used:** OIC reads **JWT Private Key Alias**, locates the private key in its own certificate store, and signs the assertion. The JWT includes the header's **`kid`**. IAM reads that `kid`, selects the registered public certificate, and verifies the signature before issuing a token. The private key itself is not placed in the JWT header or uploaded to IAM. Oracle documents that [`kid` must match the uploaded certificate alias](https://docs.oracle.com/en/cloud/paas/application-integration/rest-adapter/authenticate-requests-invoking-oic-integration-flows.html).

    **Same-name example used by this lab:** Register the public certificate in IAM as `oicidcs`; set header `kid` to `oicidcs`; upload the matching private signing key in OIC as `oicidcs`; set the connection's **JWT Private Key Alias** to `oicidcs`. These are still two registrations in two systems, even though their names are identical.

    **Different-name example:** If IAM registers the public certificate as `invoice-public-p01` and OIC stores the matching private key as `invoice-signing-p01`, use `"kid": "invoice-public-p01"` in the JWT header and `invoice-signing-p01` in the connection's **JWT Private Key Alias**. Do not change `kid` to the OIC alias merely to make the strings equal. When following the later same-name examples in this lab, substitute each recorded value in its own location.

    **Check an existing setup:** Read the IAM certificate alias and compare it with the uploaded header JSON's `kid`. Separately read the OIC Signing key alias and compare it with the connection's **JWT Private Key Alias**. Have the key owner verify that the IAM certificate contains the public key corresponding to that OIC private key; use Task 3's fingerprint check to confirm which public certificate was imported. Then test the connection in Task 7. Do not replace shared certificates or keys to resolve an alias mismatch.

    Preserve each recorded value's exact spelling and case. The inspected OCW connection uses OIC private-key alias `oicIdcs`; the new-setup examples use `oicidcs`. Do not assume they are interchangeable, and do not infer the IAM `kid` from the OIC alias without checking the registered certificate. Certificate filenames, the certificate's subject/Common Name, the OAuth client name `HITL_TASKS_JWT_CLIENT`, and its Client ID are separate values; none automatically supplies either alias.

## Task 2: Generate the Private Key and Matching Public Certificate

1. Open PowerShell and create a writable working folder under Documents. Use an empty folder or choose new filenames if these files already exist; do not overwrite an existing key pair.

    ```powershell
    <copy>New-Item -ItemType Directory -Path "$env:USERPROFILE\Documents\OIC-JWT" -Force
    Set-Location "$env:USERPROFILE\Documents\OIC-JWT"
    openssl version</copy>
    ```

2. Generate a password-encrypted RSA private key. Enter a strong passphrase when prompted and store it separately in your approved password manager.

    ```powershell
    <copy>openssl genpkey -algorithm RSA -aes-256-cbc -out oicidcs-private.pem -pkeyopt rsa_keygen_bits:2048</copy>
    ```

3. Create the matching public X.509 certificate. Enter the same key passphrase and provide your lab certificate details when prompted. A self-signed certificate is used for this training trust relationship; follow your organization's certificate requirements for other environments.

    ```powershell
    <copy>openssl req -new -x509 -sha256 -key oicidcs-private.pem -out oicidcs-public.crt -days 365</copy>
    ```

4. Inspect the certificate's subject, issuer, and validity dates. Record the expiry date for renewal.

    ```powershell
    <copy>openssl x509 -in oicidcs-public.crt -noout -subject -issuer -dates</copy>
    ```

5. Keep the files separate according to their purpose:

    | File | Destination | Purpose |
    | --- | --- | --- |
    | `oicidcs-public.crt` | IAM trusted client and trusted partner certificates | Lets IAM verify the signature |
    | `oicidcs-private.pem` | OIC → Settings → Certificates → Signing key → Private | Lets OIC sign the assertion |

    Upload only the public certificate to IAM. Keep the private key and passphrase out of workshop packages, source control, and screenshots. Generating another certificate with an unrelated key will not repair the existing trust relationship.

## Task 3: Create and Activate the HITL JWT Client Application

1. In the OCI Console, open **Identity & Security → Domains**, select the target service's compartment and identity domain, then select **Integrated applications → Add application**.

2. Select **Confidential Application → Launch workflow**. Enter `HITL_TASKS_JWT_CLIENT` as the name, appending your participant suffix when required. Create the application. If your instructor has assigned an existing application for your exclusive use, open that application instead.

3. Open **OAuth configuration → Edit OAuth configuration** and select **Configure this application as a client now**. Enable **JWT assertion** and **Refresh token**. The connection in this lab requests `offline_access`, so its client must permit refresh tokens. Leave redirect and logout URLs empty for this flow.

4. Set **Client type** to **Trusted**. Select **Import certificate**, enter certificate alias `oicidcs` or your assigned alias, and select `oicidcs-public.crt`. Complete the import. Record the exact alias for the JWT header's `kid`.

5. Add the destination resource scopes to your assigned JWT client. In **OAuth configuration → Edit OAuth configuration**, scroll to **Client configuration → Token issuance policy**. Set **Authorized resources** to **Specific**, turn **Add resources** on, and click **Add scope**. The **Add scope** panel lists resource applications; expand an application to see its individual scopes.

    Use the sample URL patterns below to identify the resource applications for your assigned environment. Replace every placeholder with the value supplied by your instructor or administrator; copy the actual registered scope from IAM.

    | Destination | Search and select the resource application | Select the individual scope |
    | --- | --- | --- |
    | Process Automation; sample URL: `https://<process-automation-host>/process` | In **Search and Filter**, enter your assigned Process Automation resource application's name or its distinguishing prefix, then click **Search**. Locate the matching application with description **Process Automation Service**. Verify it belongs to the assigned destination and click its **Expand** arrow. | Under **Select scope**, select its registered scope ending in `/process`, matching the sample pattern `https://<process-automation-host>/process`. Select **Add** to return to the OAuth configuration panel. |
    | Oracle Integration; sample audience URL: `https://<oic-primary-audience-host>:443` | Click **Add scope** again if this resource is also required. In **Search and Filter**, enter your assigned Integration instance's resource application name or its distinguishing prefix, then click **Search**. Locate the matching application with description **Integration Cloud Service** and click its **Expand** arrow. | Under **Select scope**, select the registered scope matching `https://<oic-primary-audience-host>:443urn:opc:resource:consumer::all`. Select **Add** to return to the OAuth configuration panel. Copy the full value shown by IAM; its audience hostname can differ from the instance's friendly name. |

    Select the individual scope required by your destination rather than selecting every scope under the application. The OPA resource also exposes `/decision` and a consumer scope; the OIC resource also exposes `/ic/api/`, `/decision`, and `/process`. These are separate choices. If this client will serve both destinations, add both required scopes in separate **Add scope** operations. If it serves only one destination, authorize that destination's required scope. If the expected application is missing, verify the identity domain and instance assignment with the instructor before proceeding.

6. Review the **Resources** table in the OAuth configuration panel before submitting. Verify the application name and complete scope for each row, then record which scope will be used by the connection in Task 7:

    | Target of `HITL_TASKS_JWT` | Scope to record for Task 7 |
    | --- | --- |
    | A separate Process Automation resource using its registered process scope | Sample: `https://<process-automation-host>/process` |
    | A destination configured to accept the associated Oracle Integration audience | Sample: `https://<oic-primary-audience-host>:443urn:opc:resource:consumer::all offline_access` |

    Replace the sample with the exact registered value, including the audience hostname, port, separators, and suffix. The OIC audience form has no inserted slash between `:443` and `urn`. Do not construct the scope from the designer URL or the task REST base URL, and do not combine both resource scopes into the connection merely because both are authorized for the client. Use the scope accepted by that connection's destination; a Process Automation task URL can use an associated OIC audience in some environments, so `/process` is not a universal requirement. `offline_access` is a separate OAuth scope added to the connection request; it is not one of the resource application's scope rows and requires **Refresh token** to remain enabled.

    After submitting in step 7, reopen **OAuth configuration** and confirm the required rows appear under **Resources** and the assigned client is **Active**. If the table is empty or the client is inactive, complete resource authorization and activation before proceeding. Retain unrelated resource entries.

7. Submit the OAuth configuration and select **Activate → Activate application**. Verify the application is **Active**. Copy its **Client ID** into your worksheet; you will use it as `iss` in the payload. This user-assertion connection does not require entering the application's client secret in its connection fields.

8. Open the identity domain's **Security → Trusted partner certificates** area. If you have left the domain page, return through **OCI Console → Identity & Security → Domains → your compartment → your target identity domain → Security**, then locate **Trusted partner certificates**. Use the domain that issues tokens for Process Automation, matching the **Access Token URI** you will configure in Task 7. Oracle documents trusted-partner certificate registration as an additional prerequisite alongside the confidential application's certificate configuration. See [JWT user assertion prerequisites](https://docs.oracle.com/en/cloud/paas/application-integration/rest-adapter/authenticate-requests-invoking-oic-integration-flows.html).

9. Check the existing certificate list before importing. Look for alias **`oicidcs`**, or the unique alias assigned by your instructor, such as **`oicidcs-p01`**. Inspect the certificate's start date, end date, and thumbprint. If the same certificate is already present and currently valid, retain it and skip to step 13. Matching the alias alone does not establish that the certificate matches your private key. If the alias belongs to another certificate, use a new assigned alias and update the client certificate and JWT header consistently; do not replace another participant's certificate.

10. Prepare the public certificate for the trusted-partner import. Oracle's import instructions specify **DER** encoding. The OpenSSL command in Task 2 creates `oicidcs-public.crt` in **PEM** encoding, so open PowerShell in your certificate working folder and convert the same certificate:

    ```powershell
    <copy>Set-Location "$env:USERPROFILE\Documents\OIC-JWT"
    openssl x509 -in oicidcs-public.crt -outform DER -out oicidcs-public.der</copy>
    ```

    The resulting `oicidcs-public.der` contains the same public certificate in a different encoding. This command does not generate a new key pair. Keep `oicidcs-public.crt` for the client certificate configuration in step 4; use `oicidcs-public.der` for the trusted-partner import below.

11. Select **Import certificate** in the **Trusted partner certificates** area and complete these fields:

    | Field | Value for this lab |
    | --- | --- |
    | Alias | `oicidcs`, or your assigned unique alias such as `oicidcs-p01` |
    | Certificate | Select or drag and drop `oicidcs-public.der` from your working folder |

    Verify that the selected filename appears in the **Certificate** field, then select **Import**. Upload only the public certificate here. The matching `oicidcs-private.pem` is imported into OIC separately in Task 5. See [Importing a trusted partner certificate](https://docs.oracle.com/en-us/iaas/Content/Identity/trustedpartnercert/import-trusted-partner-certificate.htm).

12. Verify that the imported alias appears in the trusted-partner certificate list. Check that the current date falls between its start and end dates. Display the local certificate's SHA-256 fingerprint with:

    ```powershell
    <copy>openssl x509 -in oicidcs-public.crt -noout -fingerprint -sha256</copy>
    ```

    Compare the hexadecimal fingerprint with the **SHA-256 thumbprint** displayed in IAM, ignoring colon separators and letter case. If that thumbprint is not displayed, select the certificate and **View** to inspect its details; compare the available thumbprint using the corresponding algorithm. A SHA-1 comparison can be generated with `openssl x509 -in oicidcs-public.crt -noout -fingerprint -sha1`. Do not proceed with a mismatched or expired certificate. See [Viewing trusted-partner certificate details](https://docs.oracle.com/en-us/iaas/Content/Identity/trustedpartnercert/view-details-trusted-partner-certificate.htm).

13. Record the aliases and confirm the references below. This lab uses the same spelling in all four places to simplify setup. If you use a participant-specific alias, replace `oicidcs` consistently.

    | Configuration location | Value for this lab | What it identifies |
    | --- | --- | --- |
    | IAM confidential application → OAuth configuration → Trusted client certificate | `oicidcs` | Public certificate imported in step 4 |
    | IAM identity domain → Security → Trusted partner certificates | `oicidcs` | Matching public certificate registered in this task |
    | JWT header JSON → `kid` | `"kid": "oicidcs"` | IAM public-certificate identifier used to verify the assertion |
    | OIC connection → JWT Private Key Alias | `oicidcs` | Matching private Signing key uploaded into this OIC instance in Task 5 |

    The OIC private-key alias can technically differ from the IAM certificate alias, but it must reference the matching private key. Follow the consistent naming above for this lab. The OAuth application name `HITL_TASKS_JWT_CLIENT` and its Client ID are separate values; neither replaces the certificate alias.

14. Confirm readiness before moving to Task 4: the confidential application is **Active**, the exact Process Automation scope is authorized, and the matching trusted-partner certificate is present with valid dates and the expected thumbprint. After completing Tasks 4 through 6, use **Task 7 → Test → Save** to verify the complete JWT connection. The certificate-list check verifies registration; successful token acquisition verifies authentication, and the later task API exercise verifies the user's task permissions. Retain unrelated certificates throughout these steps.

## Task 4: Verify the Asserted User and Resource Access

1. In the target identity domain, open **Users** and verify the exact username you intend to assert. Record that username for `sub`; a display name or an email address that differs from the registered username can fail authentication. **This remains an individual username when access is granted through a group. Do not put a group name or group identifier in the JWT `sub` field.**

2. Have the service administrator verify the user's Process Automation access. Access may be assigned directly to the user or through a group, but group-based setup requires the following additional checks:

    | Assignment method | What to verify |
    | --- | --- |
    | Direct user assignment | The exact asserted user has the application roles and workflow/task participation required by the target application |
    | Group assignment | The exact asserted user belongs to the intended identity-domain group, and that group is assigned the required application roles and workflow/task participation |

    On your own instance, open **OCI Console → Identity & Security → Domains → target domain → Groups → intended group**. Verify its members and add the authorized test user if missing, using the destination's user-selection workflow. Retain existing authorized members. On a shared OICBootcamp instance, use the instructor-prepared assignments; ask the instructor to resolve a missing membership rather than changing shared groups yourself.

3. To assign a Process Automation application role to a group on your own instance, an authorized administrator opens **target identity domain → Oracle Cloud Services → destination Process Automation instance → Application roles**, expands the required role's details, then selects **Assigned groups → Manage → Show available groups**. Select the intended group and click **Assign**. Some console layouts expose **Assign groups** directly from the role's menu. Select only the role required for the target application; do not grant administrator access solely for invoice approval. See Oracle's [application-role assignment to groups](https://docs.oracle.com/en/cloud/paas/process-automation/admin-process-automation/assign-idcs-application-roles-groups-identity-domain.html).

4. Separately verify the target workflow or task's participant assignment. Where the application uses an approver group or application role, confirm that it resolves to the asserted user through the intended group membership. An identity-domain service-role assignment alone does not assign every task to that group. A task assigned to another user or group does not become accessible merely because token acquisition succeeds. Oracle distinguishes [identity users/groups and process-application permissions](https://docs.oracle.com/en/cloud/paas/process-automation/user-process-automation/users-groups-permissions.html).

5. If group membership is also used for **MCP gateway business-role** access, configure that separately in **Oracle Integration → Settings → Business roles → Account Payable or Finance → Members → Add members → Group**, selecting the authorized identity group. This is a different assignment from Process Automation application roles. On a shared instance, retain the prepared business-role assignments. The detailed role procedure is in [Instructor Preparation, Task 2](../instructor-guide/instructor-guide.md). Neither a group assignment nor enabling the OAuth client alone grants all task access.

6. Verify that the application's authorized resource scope matches the target and that applicable network policies permit the token and task calls. After any authorized membership change, obtain a fresh session/token and test as the actual asserted user. Check both an assigned synthetic task and a task the user must not access. Record token acquisition, task visibility, and action authorization separately; a successful connection Test alone does not prove group-based task participation.

## Task 5: Import the Private Signing Key into OIC

1. Open the OIC instance containing your participant connection and select **Settings → Certificates → Upload**.

2. Complete the upload with these values:

    | Field | Value |
    | --- | --- |
    | Alias name | `oicidcs`, or your unique assigned OIC alias |
    | Type | Signing key |
    | Category | Private |
    | Key file | `oicidcs-private.pem` from Task 2 |
    | Private signing key password | Passphrase entered when generating the private key; appears after selecting an encrypted key |

3. Click **Upload**. Confirm the table lists your alias as a configured **Private Signing key**. OIC supports PKCS1 or PKCS8 signing-key files; the OpenSSL command creates an encrypted PKCS8 PEM key. See [Upload a certificate to connect with external services](https://docs.oracle.com/en/cloud/paas/application-integration/rest-adapter/upload-ssl-certificate.html).

4. Copy this table's alias exactly for **JWT Private Key Alias**. Repeat the import in each destination OIC instance where the connection will run. Reusing an IAM application does not copy the private key to another instance.

## Task 6: Create the JWT Header and Payload JSON Files

1. Download [jwt-header.json](files/jwt-header.json) and [jwt-payload.json](files/jwt-payload.json), or create equivalent UTF-8 JSON files with the following contents. These are adapter input templates; OIC generates and signs the assertion from them.

2. Set the header's `kid` to your **IAM public-certificate alias**. Use `RS256` for the algorithm.

    ```json
    <copy>{
      "alg": "RS256",
      "typ": "JWT",
      "kid": "oicidcs"
    }</copy>
    ```

3. Replace `<oauth-client-id>` and `<asserted-username>` in the payload with your worksheet values. The workshop's working configuration uses the audience below. Verify the accepted audience when targeting another identity domain. Do not use the Process Automation resource scope as the JWT audience.

    ```json
    <copy>{
      "iss": "<oauth-client-id>",
      "sub": "<asserted-username>",
      "aud": "https://identity.oraclecloud.com/",
      "nbf": "",
      "exp": "",
      "iat": "",
      "jti": ""
    }</copy>
    ```

4. Keep the time and identifier fields empty for this OIC adapter configuration, which generates the assertion at token-request time. These inputs matched the successfully tested workshop connection. If you generate a signed JWT outside the adapter, supply valid dynamic claims instead; this template is not a ready-to-send JWT. Oracle describes the claim meanings in [Client/User JWT Assertion](https://docs.oracle.com/en-us/iaas/Content/Identity/api-getstarted/ClientAssertion.htm).

5. Save the files with `.json` extensions and upload each into its matching connection field in Task 7. Do not put a private key, key passphrase, client secret, or access token in either file.

## Task 7: Configure and Test the Human Task JWT Connection

1. Open your participant project, select **Integration → Connections**, and open the `HITL_TASKS_JWT` connection. For an imported connection, complete its Draft configuration. If creating it separately, create a **REST** adapter connection named `HITL_TASKS_JWT` with role **Invoke**, and ensure the integration references it.

2. Select **Configure a connection**, choose **REST API Base URL** (stored as `restUrl`), and enter `https://<process-automation-host>/process/api/v1` for your target service.

3. Under **Security**, choose **OAuth using JWT User Assertion** and enter the following:

    | Field | Value |
    | --- | --- |
    | Access Token URI | `https://<identity-domain-host>/oauth2/v1/token` |
    | JWT headers in json format | Upload your completed `jwt-header.json` |
    | JWT payload in json format | Upload your completed `jwt-payload.json` |
    | JWT Private Key Alias | Exact OIC private signing-key alias from Task 5 |

4. Expand **Optional security → Scope**. Use the exact full scope authorized in IAM for this destination task service, followed by one space and `offline_access`. **The inspected OCW HITL Tasks connection uses the OIC audience form**, not the `/process` form:

    ```
    <copy>https://<oic-primary-audience-host>:443urn:opc:resource:consumer::all offline_access</copy>
    ```

    Replace the placeholder with the assigned full IAM scope; do not infer it from the runtime/designer hostname. Preserve `:443urn:` exactly if that is what IAM registers; do not insert a slash or otherwise normalize it. Do not include quotation marks, a trailing backslash, or `ORG` unless an administrator explicitly identifies an additional registered scope of that name. `ORG` is not present in the inspected connection.

    Some Process Automation deployments instead authorize the following form. Use it **only when it is the scope registered for your target**:

    ```
    <copy>https://<process-automation-host>/process offline_access</copy>
    ```

    On the shared instance, use the instructor-assigned scope matching the prepared connection. On your own instance, open **OCI Console → Identity & Security → Domains → target domain → Oracle Cloud Services → associated service application → OAuth configuration**, inspect its audience/resource scopes, and select the exact full scope in the JWT confidential client's **Authorized resources / Add scope** configuration. Match that selection in this connection. The Connection URL may still end in `/process/api/v1` while the OAuth scope uses the OIC audience form; they serve different purposes. Leave **Access Token Request** empty for this configuration. See Oracle's [Process Automation scope example](https://docs.oracle.com/en/cloud/paas/process-automation/rest-api-proca/OAuth_useincalls.html) and [scope differences across provisioning models](https://docs.oracle.com/en/cloud/paas/visual-builder/visualbuilder-building-applications/connect-oracle-process-automation-apis.html).

    The reference currently shows Configured and 100% progress. This is an inspection of its saved settings, not a new runtime test. In your destination, complete **Test → Save** in Step 6 and a permitted read-only task call as the asserted user before treating the setup as verified.

5. Select **Public gateway** for this publicly reachable training endpoint. Retain the assigned defaults for optional TLS and identity-keystore properties. The private signing-key alias belongs in **JWT Private Key Alias**.

6. Save if prompted, click **Test**, and wait for the successful connection-test message. Then click **Save** and wait for save completion. Return to the project and verify **Configured** and **100%** configuration progress. Use Task 8 if testing fails.

7. Open **HITL - Get Task Status** and verify it references the configured connection. After all other connections and dependencies are ready, return to **Lab 1, Tasks 7 and 8** to add all seven integrations to a deployment profile and activate once. A successful connection test does not activate integrations or prove every user's task permissions; validate the approval round trip in Lab 8.

## Task 8: Resolve Common Setup Errors

1. Match the reported error to the configuration area below, correct your participant settings, and repeat **Test → Save**.

    | Symptom | Check and correction |
    | --- | --- |
    | Could not retrieve signing key for alias | Open Settings → Certificates in this OIC instance. Verify the exact alias, Private category, Signing key type, configured status, and successful key import. A public certificate alone cannot sign. |
    | `invalid_client` or HTTP 401 during token acquisition | Verify Active client, correct Client ID in `iss`, target identity domain, Trusted client type, matching IAM certificate and private key, and header `kid`. |
    | `invalid_grant` | Check the exact username in `sub`, accepted audience, certificate trust, validity dates, and the reported assertion-time error. |
    | `invalid_scope` | Copy the exact Process Automation scope from IAM, authorize it for this client, and enable Refresh token when requesting `offline_access`. |
    | HTTP 403 during a task API call after Test succeeds | Check the asserted user's target roles, task assignment, and workflow participation. If the invoke mapper sets Security Properties → Subject, verify that runtime user's permissions too. |
    | Permission denied while creating key files | Use a writable folder such as Documents → OIC-JWT. |
    | Same configuration fails in another environment | Recheck target URL, token issuer, scope, Client ID, username, certificate trust, and local OIC key import together. |

2. Record readiness without recording credentials: application Active, certificate trusted, private signing-key alias available, exact scope authorized, user access verified, connection Test successful, and connection saved as Configured.

3. Retain your private key securely and plan renewal before certificate expiry. Update the corresponding IAM certificate and OIC signing-key references together when rotating the key pair.

## Task 9: Set Up the HITL Inbox Recipe for an AI Chat Client

1. Check whether your instructor has already provided **Check your inbox and approve tasks** and its MCP endpoint in the assigned environment. This is a separate project from **Invoice Processing-MCP GW**. Choose the appropriate path:

    | Environment | Action |
    | --- | --- |
    | Shared OICBootcamp instance | Use the instructor-prepared provider and assigned endpoint. Skip installation and changes to shared provider resources. If it is missing or unavailable, ask the instructor to provision it; do not install another copy or overwrite the shared project. |
    | Own integration instance | An authorized instructor/administrator checks for an existing suitable provider first. If present, verify and reuse it. If missing, install the recipe into your own destination instance using Steps 2–4, then configure it using the remaining steps. |

    The inspected reference instance is for inspection only. Do not install, update, modify, delete, activate, or reconfigure resources there while following these instructions.

2. In your **own destination instance**, open **Home → Browse solutions** to display the **Integration store**. Select **Recipe** and use the catalog search to find **Human in the loop — AI chat client | Check your inbox and approve tasks**. Open the recipe card to inspect its details before selecting an installation action. The inspected catalog shows:

    | Recipe property | Inspected value |
    | --- | --- |
    | Built by | Oracle |
    | Project code | `ORCL-R-HITL_APPR_MCPAPP` |
    | Version | `27.01.0000` |
    | Purpose | Search assigned tasks, review details, and approve or reject with an optional comment from an AI chat client |
    | Supported chat clients listed | ChatGPT and Claude |

    The reference catalog labels this recipe STAGED and In use. Availability and version can differ in your destination. If it is unavailable, have the instructor supply an approved compatible project archive following **Instructor Only: Configure a New Environment, Task 10**. Do not select an unrelated HITL recipe as a substitute.

3. If the recipe is already **In use** in your destination, locate its installed project in **Projects** and verify it before proceeding; do not reinstall or use **Get latest** just to repeat the setup. If it is not installed, choose **Get** on the matching recipe in your own instance, review the installation details, and complete the destination installation workflow. Use an assigned unique name or identifier if required, retaining unrelated projects. Installation is not performed in the reference instance as part of this lab review.

4. Open the resulting **Check your inbox and approve tasks** project. Record its actual project identifier and verify these resources. The reference versions are shown for comparison; use the versions approved for your destination:

    | Resource | Reference configuration |
    | --- | --- |
    | List Tasks integration | 1.0.1 |
    | UpdateTaskPayload integration | 1.0.1 |
    | Get Task Details integration | 1.0.2 |
    | Submit Task Action integration | 1.0.0 |
    | HITL Tasks connection | REST, Trigger and invoke, identifier `HITL_TASKS` |
    | REST Connection | REST, Trigger |
    | List Tasks tool | UI app tool backed by the List Tasks integration |

5. For an own-instance installation, open **Integration → Connections → HITL Tasks**. Use the **same tested destination properties as `HITL_TASKS_JWT`** from Task 7: Process Automation URL ending in `/process/api/v1`, **OAuth using JWT User Assertion**, destination token URI, approved JWT header and payload JSON, exact local private signing-key alias, authorized OIC audience scope, and assigned access type. For the **Scope** field, use this sample pattern with your destination's exact IAM-registered audience value:

    `https://<oic-primary-audience-host>:443urn:opc:resource:consumer::all offline_access`

    Replace `<oic-primary-audience-host>` with the registered audience hostname; do not enter the placeholder literally or substitute the designer hostname. Preserve `:443urn:` exactly, with no inserted slash. `offline_access` is a separate scope, separated by a space, and requires **Refresh token** on the OAuth client. The connection URL remains the Process Automation task API URL; the scope identifies the authorized OIC audience. Retain the imported Trigger and invoke role and identifier. The invoice connection's Invoke role does not automatically make it a compatible shared override; reuse its properties rather than forcing an incompatible override. A project installation does not install a private signing key or establish IAM certificate trust.

6. Test and Save **HITL Tasks** until Configured. Verify the **REST Connection** trigger's security configuration for the destination, Test, and Save it as Configured. Check that all four integrations reference the configured destination connections. Preserve their runtime user/Subject mappings; a fixed JWT test user's success does not prove the app can access tasks as each approver. Detailed fields and checks are in **Instructor Only: Configure a New Environment, Task 11**.

7. Verify the imported tools and UI app before deployment. Reuse the installed **List Tasks** UI app and its HTML. Verify the supporting **Submit Task Action**, **Get Task Details**, and **UpdateTaskPayload** tools reference their matching integrations. If anything is missing, follow **Instructor Only: Configure a New Environment, Task 13** to configure the UI app and its tool bindings; a new generic form alone does not reproduce the inbox experience.

8. In the destination project, create or reuse the **HITL Approver Application** deployment profile. Include all four integrations and all four project tools, Save, and Activate when required. Confirm all four integrations are Active. The reference profile's descriptive label is HITL Approver Application; its name/version is `27.01`. Detailed profile selections are in **Instructor Only: Configure a New Environment, Task 12**. Do not activate or redeploy the shared reference project.

9. In **Design → MCP**, verify or enable **Enable MCP server** in your own provider project and save if prompted. Older layouts expose this switch in **Edit details**. Copy the actual destination **Server URL**:

    ```
    <copy>https://<destination-runtime-host>/mcp-server/v1/projects/<destination-approver-project-identifier>/mcp</copy>
    ```

    Shared-instance learners obtain this URL from the instructor without changing the shared provider. This is the downstream **HITL Workspace MCP Server** endpoint, not the invoice project's local MCP URL or the client-facing gateway URL.

10. In the participant invoice project, configure the existing Draft **HITL Workspace MCP Server** registration using this provider URL and the JWT authentication settings assigned in **Lab 3, Task 2**. Test and Save until Configured. Verify the discovered `LIST_TASKS`, `LIST_TASKS_ACTION`, `SUBMIT_TASK_ACTION`, `GET_TASK_DETAILS`, and `UPDATETASKPAYLOAD` operations. An app-callable generated action is distinct from a separate project-tool card; inspect actual discovery rather than creating a duplicate to satisfy a count.

11. Have the instructor verify the approver's **Finance** business-role membership and the workspace tool filter in Lab 5, plus the user's Process Automation task participation from Task 4. After configuring the gateway in Lab 6, use an MCP App-capable client and an authorized synthetic task to verify inbox rendering, task details, approval/rejection, and status retrieval as the intended user. A Configured connection or an HTML preview alone does not establish runtime task access. Follow **Instructor Only: Configure a New Environment, Task 14** for the complete provider checks.

12. Record readiness: provider installed or assigned, connections Configured, integrations Active, UI app and supporting tools Configured, project MCP enabled, provider URL recorded, workspace registration tested, and authorized approver access verified. Keep credentials and private-key material out of the record. Installation, activation, and runtime approval steps here describe work in your own assigned environment; none were executed against the reference instance during inspection.

Return to [Lab 1](../configure-connections/configure-connections.md) to finish configuring the remaining invoice connections and activate its deployment profile. For the detailed provider procedure, open [Instructor Only: Configure a New Environment](../instructor-environment/instructor-environment.md), Tasks 10–14.

## Learn More

- [JWT user assertion prerequisites](https://docs.oracle.com/en/cloud/paas/application-integration/rest-adapter/authenticate-requests-invoking-oic-integration-flows.html)
- [Oracle Integration signing-key upload](https://docs.oracle.com/en/cloud/paas/application-integration/rest-adapter/upload-ssl-certificate.html)
- [IAM client and user assertion claims](https://docs.oracle.com/en-us/iaas/Content/Identity/api-getstarted/ClientAssertion.htm)

## Acknowledgements

* **Author** - Subhani Italapuram, Technical Director, Partner Enablement, Oracle Integration
* **Last Updated By/Date** - Subhani Italapuram, Dec 2026
