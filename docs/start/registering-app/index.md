---
title: Registering your application
---

# Registering your application

We are now ready to register our application using the Web Console. Load the console for the [Radix cluster](../radix-clusters/index.md) that you want to use. Click "Create new app" in the top right of the page and follow the instructions there to integrate the GitHub repository with Radix.

Remember that we can always change the 📖 [`radixconfig.yaml`](../../radix-config/index.md) file and the `Dockerfile`(s) after registration to change how the application builds and deploys.  

Here is an example of how a new application registration could look like  

![CreateApplication](./create-application.png)

:::tip
The **Configuration Item** and **Administrators** fields are optional in the Playground cluster.
:::

## Administrators

The **Administrators** field takes one or more Microsoft Entra ID groups. Both security groups and Microsoft 365 groups work, so you can use an existing Teams team or Outlook group. Members of these groups get the [Radix Application Admin role](../../docs/topic-security/index.md#radix-application-admin-role) and can view and change everything about the application. Start typing a group name and pick it from the drop-down list.

Radix only accepts groups here, not individual users or email addresses. If you don't have a suitable group, create one in the Equinor self-service portal at [ans.equinor.com](https://ans.equinor.com): choose **Azure**, then **Microsoft Entra ID Group**, then **Create new Entra ID group**. Pick a group you're a member of yourself, otherwise you lose administrator access to the application once it's registered.

In the Playground cluster you can leave the field empty, but that doesn't make the application private to you. Every Radix Playground user can then administer it. Add a group when you want to limit who can change the application. The production zones require at least one group.

## Deploy key

When registering the application, Radix will create a **Deploy key** for the GitHub repository. This key is used to read the `radixconfig.yaml` file and other files in the repository, and it is not used for writing to the repository.

This key can be copied from the Radix Web Console, Configuration page, and put to the GitHub repository Deploy keys: `https://github.com/<user-organization>/<repo-name>/settings/keys`.

![Deploy key for new app](deploy-key-for-new-app.png)

This deploy key can be found later in the Radix Web Console, under the **Configuration** tab of the application.

![Deploy key for existing app](deploy-key-for-existing-app.png)