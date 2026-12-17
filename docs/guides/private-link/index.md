---
title: Private Links
---

The creation of Private Endpoints in Radix is a semi-automated process, and the destination subscription must be part of Omnia Standalone.

:::warning
**All private links are shared across the cluster**. In other words, a private link does not replace authentication. However, it helps improve security and reduce network latency by avoiding internet traffic and routing data through private channels.
:::

## Prerequisite

The destination subscription must be whitelisted in an Azure policy managed by [Solum](https://github.com/equinor/Solum). The policy allows the creation of Private Endpoints Connections only to Private Link Services in a list of whitelisted subscriptions.

:::tip Check if the subscription is whitelisted
**Important:** If the target subscription is in the exemption list `Allow S940 external endpoints` (for Platform, Platform 2, and Platform 3) or `Allow S941 external endpoints` (for Playground) in the [OPS-Deny-PE-Cross-Subs policy](https://github.com/equinor/Solum/blob/master/src/platform/policyConfig/policysets/OPS-Deny-PE-Cross-Subs.json#L101), the requirements are met.
:::

### How to add whitelist for your subscription

You can whitelist the subscription yourself by creating a pull request in the Solum repo, or you can ask the Radix team to do it for you.

#### Option 1: Create a pull request in the Solum repo

Fork [the Solum repo](https://github.com/equinor/Solum), and add your subscription to the appropriate exemption list in `/src/platform/policyConfig/policysets/OPS-Deny-PE-Cross-Subs.json`.

**For Radix Platform (North Europe), Platform 2 (West Europe), and Platform 3 (Sweden Central):**

```json showLineNumbers=100 {3,14}
{
  "policyDefinitionId": "/providers/Microsoft.Management/managementgroups/Omnia/providers/Microsoft.Authorization/policyDefinitions/OP-Allow-PrivateEndpoint-To-These-Subs",
  "policyDefinitionReferenceId": "Allow S940 external endpoints",
  "parameters": {
    "subscriptionId": {
      "value": "ded7ca41-37c8-4085-862f-b11d21ab341a"
    },
    "externalSubscriptionIds": {
      "value": [
        "<subscriptionId>",
        "<subscriptionId>",
        "<subscriptionId>",
        ...,
        "<your subscriptionId>",
```

**For Radix Playground:**

```json showLineNumbers=175 {3,14}
{
  "policyDefinitionId": "/providers/Microsoft.Management/managementgroups/Omnia/providers/Microsoft.Authorization/policyDefinitions/OP-Allow-PrivateEndpoint-To-These-Subs",
  "policyDefinitionReferenceId": "Allow S941 external endpoints",
  "parameters": {
    "subscriptionId": {
      "value": "16ede44b-1f74-40a5-b428-46cca9a5741b"
    },
    "externalSubscriptionIds": {
      "value": [
        "<subscriptionId>",
        "<subscriptionId>",
        "<subscriptionId>",
        ...,
        "<your subscriptionId>",
```

Commit your changes and create the pull request. Include this line in the description, filled in with the Technical owner's details:

> This PR needs to be approved by Technical owner `@githubuser` and `name`

When the pull request is approved and merged, Solum updates the policy.

#### Option 2: Ask the Radix team to whitelist the subscription

Select **Please help whitelist our subscription in Solum** when you [request the Private Link](#request-the-private-linkendpoint), and provide:

- The subscription ID
- The GitHub username and name of the subscription's Technical owner

## Request the Private Link/Endpoint

Request a new Private Link by creating an issue in the Radix internal repo: [request a new private link](https://github.com/equinor/radix-internal/issues/new?template=privatelink.yaml).

:::tip
Connecting to Log Analytics, Application Insights, or other Azure Monitor resources? See [Private Link to Azure Monitor](#azure-monitor) for the extra steps.
:::

### Find the correct Resource ID {#find-resource-id}

Copy the Resource ID from the resource's JSON definition, not from the **Resource ID** field at the top of the JSON View. The field at the top isn't always consistent with the actual ID. For example, it may show `resourcegroups` in lowercase, while the real ID uses `resourceGroups`. Use the exact value from the JSON document to avoid problems with mismatched casing.

To get the correct ID:

1. In the Azure Portal, open the destination resource.
2. On the **Overview** page, click **JSON View** in the top-right corner.
3. Scroll down in the JSON document to the `"id"` property.
4. Copy the value of `"id"`, without the surrounding quotes.

![Copy the id property from the JSON document, not the Resource ID field](./copy-resource-id.png "Copy the id property from the JSON document, not the Resource ID field")

### Fill in the request form

The form asks for the following. Fill in all fields marked as required. The form doesn't enforce every one of them, but the Radix team needs them to process your request.

| Field | Required | Description |
|---|---|---|
| **Subscription is whitelisted by Solum?** | Yes | Confirm that the subscription is already whitelisted, or ask the Radix team to whitelist it. See [Prerequisite](#prerequisite). |
| **Resource ID** | Yes | The ID of the destination resource, for example `/subscriptions/<subscriptionId>/resourceGroups/<resourceGroup>/providers/Microsoft.Sql/servers/<serverName>`. See [Find the correct Resource ID](#find-resource-id). |
| **Sub-resource Type** | Yes | The target sub-resource, such as `sqlServer`, `blob`, `vault`, or `azuremonitor`. See [Private Link resources](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview#private-link-resource) for the full list. |
| **Subscription Technical Owner** | Yes | The GitHub username of the subscription's Technical owner. |
| **Radix Platform** | Yes | The Radix cluster that hosts your application: Radix Platform (North Europe), Radix Platform 2 (West Europe), Radix Platform 3 (Sweden Central), or Radix Playground. |
| **FQDN** | No | The fully qualified domain name of the resource, for example `myserver.database.windows.net`. Some resource types, such as Azure SQL, require it. |

### Approve the Private Endpoint connection

The Radix team processes the request and creates the Private Link if all requirements are met. You'll then receive an email saying *Private link is created but needs manual approval in Azure Portal*.

The connection shows up as a pending request on the destination resource. To approve it:

1. In the Azure Portal, open the destination resource.
2. Go to **Networking** > **Private endpoint connections**. The exact location varies slightly by resource type.
3. Select the pending connection and click **Approve**.

Once you approve the connection, Azure creates the Private Endpoint and establishes the Private Link between Radix and your resource. You can keep using the same FQDN to access the resource.

## Private Link to Azure Monitor {#azure-monitor}

Azure Monitor resources don't get their own Private Endpoints. Instead, you group them in an [Azure Monitor Private Link Scope (AMPLS)](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/private-link-security), and Radix connects to the scope through the `azuremonitor` subresource. One Private Link covers all resources you add to the scope.

The `azuremonitor` subresource covers:

- Log Analytics workspaces
- Application Insights components
- Data Collection Endpoints (DCE)

### Before you request

Requesting this Private Link involves two steps:

1. **Whitelist the subscription.** Follow the same Solum procedure described in [Prerequisite](#prerequisite).
2. **Grant Radix permission on the scope.** In the Azure Portal, open your Azure Monitor Private Link Scope and select **Access control (IAM)** > **Add** > **Add role assignment**. Choose **Log Analytics Contributor**, or another role that lets the assignee create Private Endpoint connections on the scope, and then assign it to the service principal `radix-id-gitrunner-privatelinks-{zone}`. Replace `{zone}` with the zone of the Radix cluster that hosts your application.

On the **Members** tab, select **"User, group, or service principal"** (1). Then click **Select members** (2) and search for `radix-id-gitrunner-privatelinks-{zone}`.

![Add role assignment to the Radix service principal](./azure-monitor-role-assignment.png "Add role assignment to the Radix service principal")

:::warning
This role assignment applies only to Private Links that use the `azuremonitor` subresource. For other resources, such as SQL databases or storage accounts, you don't need it. For Azure Monitor, Radix can't create the Private Endpoint until the role assignment is in place.
:::

:::tip
You only need the role assignment while Radix creates the Private Endpoint. Once the Private Link is established, you can delete the role assignment.
:::

### Request the Private Link

Create a request as described in [Request the Private Link/Endpoint](#request-the-private-linkendpoint), and select `azuremonitor` as the **Sub-resource Type**. For **Resource ID**, use the ID of the Azure Monitor Private Link Scope, not the ID of an individual workspace or Application Insights component. Follow [Find the correct Resource ID](#find-resource-id) to copy it. The ID looks like this:

```text
/subscriptions/<subscriptionId>/resourceGroups/<resourceGroup>/providers/microsoft.insights/privateLinkScopes/<scopeName>
```

When you [approve the connection](#approve-the-private-endpoint-connection), open the Azure Monitor Private Link Scope and select **Private Endpoint connections**. Don't look for it on the individual workspaces.
