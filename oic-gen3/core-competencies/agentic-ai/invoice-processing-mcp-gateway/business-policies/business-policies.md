# Validate Invoice Amounts with a Business Policy

## Introduction

A business policy evaluates the selected tool's input before the gateway forwards its request. In this lab, reproduce **No Large Invoice**, which denies `CREATE_INVOICE_ACTION` when `InvoiceAmount` is greater than 100000.

For both a cloned project on a shared instance and an imported project on your own instance, first inspect the existing business policies in your participant copy. Reuse **No Large Invoice** if it is already present, verify its destination server, actual tool identifier, and rule, and complete its configuration if needed. Create it only when missing. Keep the shared source project unchanged.

Estimated Time: 10 minutes

### Objectives

In this lab, you will:

- Bind an amount policy to the invoice action.
- Generate or enter the reference JavaScript rule.
- Test threshold boundaries and identify input-validation gaps.

### Prerequisites

This lab assumes you have:

- Completed Lab 3.
- Confirmed the mapped identifier and input schema for `CREATE_INVOICE_ACTION`.

## Task 1: Verify or Create No Large Invoice

1. On the participant project's **MCP gateway** page, inspect **Business policies**; use **View all** if necessary. Search for **No Large Invoice**. If it exists, open it and continue with Step 3. Check its settings even if it already shows Configured; an imported or cloned policy may retain a source-server or tool reference.

2. Only if it is missing, click **Add** or **+**, enter `No Large Invoice`, and create the policy. Do not create a duplicate to repeat this lab.

3. Select these values in the business policy editor:

    | Field | Value |
    | --- | --- |
    | MCP Server | Local MCP Server |
    | MCP Tool | `CREATE_INVOICE_ACTION`, or its verified participant equivalent |

4. Review **Tool Payload**. The inspected reference includes `InvoiceNumber`, `InvoiceAmount`, `InvoiceDate`, `BusinessUnit`, `VendorName`, and `VendorSite`. Preserve the field names and types required by your actual schema.

## Task 2: Define the Reference Rule

1. Inspect the existing rule first. If it already implements the amount limit and messages below, retain it and continue to Task 3 to test it. If the rule is missing or needs correction in your participant copy, use **AI Assist** with this instruction:

    ```
    <copy>Deny when invoice amount is greater than $100,000 and include a detailed error or success message</copy>
    ```

2. When generating a missing or replacement rule, click **Generate rules** and review the result. To reproduce the inspected reference exactly, enter this rule body:

    ```javascript
    <copy>if (input.InvoiceAmount > 100000) {
        deny('Invoice amount exceeds the maximum allowed limit of $100,000.');
    } else {
        allow('Invoice amount is within the allowed limit.');
    }</copy>
    ```

3. The editor supplies the surrounding `function(input, allow, deny)` wrapper. Paste only the body, validate syntax, and save.

4. Record that this policy is bound to **`CREATE_INVOICE_ACTION`**. It is not automatically applied to another tool merely because that tool has a similar name. Lab 7 verifies the actual confirmation-form submission route.

## Task 3: Test the Boundary

1. Open the policy **Test** tab. Use a complete schema-valid payload supplied by the instructor, changing only `InvoiceAmount` for each case.

    | InvoiceAmount | Expected amount-rule decision |
    | --- | --- |
    | 25000 | Allow |
    | 100000 | Allow |
    | 100000.01 | Deny |
    | 150000 | Deny |

2. Keep the test currency fixed to the workshop's USD scenario. This comparison does not perform currency conversion.

3. Record the denial message and confirm it identifies the $100,000 limit.

## Task 4: Inspect Input-Validation Limits

1. Test a missing amount, an empty value, a nonnumeric value, and a negative amount where the tool schema permits those inputs.

2. Record whether each is rejected by schema validation or reaches the policy. The reference rule only compares the amount; it does not explicitly validate presence, numeric type, or positivity.

3. If extending the exercise, add stricter validation in a separate participant policy and document its difference from the reference. Do not treat the amount-only rule as a complete invoice validator.

4. Return to **MCP gateway** and confirm the reused or newly created **No Large Invoice** policy is **Configured** and has passed the boundary tests. It takes effect after you attach it to the gateway in Lab 6. Record its actual identifier so you attach the verified policy rather than a similarly named duplicate.

You may now **proceed to the next lab**.

## Acknowledgements

* **Author** - Subhani Italapuram, Technical Director, Partner Enablement, Oracle Integration
* **Last Updated By/Date** - Subhani Italapuram, Dec 2026
