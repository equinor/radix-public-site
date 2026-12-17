---
title: Features in Radix
displayed_sidebar: featuresSidebar
---

# Features in Radix

Sorted alphabetically.


## Alerting and notification

Radix can send alerts about failing pipeline jobs, components or jobs to Slack using Incoming Webhooks.

[Guide](../guides/alerting/index.md)

## Authentication

[Guide](../guides/authentication/index.md) -
[Radix config reference](../radix-config/index.md#authentication)

### OAuth service

Radix provides built-in configuration for adding OAuth2 authorization with OIDC to the component. Common `oauth2` settings can be configured at component level and/or in the component's `environmentConfig` section.

[Guide](../guides/authentication/index.md#using-the-radix-oauth2-feature) -
[Radix config reference](../radix-config/index.md#oauth2)

### EasyAuth

Radix EasyAuth puts all public components behind a sign-in page. By default, all Equinor employees and consultants get access, and you can limit it further to your own groups. You enable it with a single annotation in `radixconfig.yaml`, without an app registration or secrets. EasyAuth is currently available in the Playground cluster.

[Guide](../guides/easyauth/index.md)

## Azure Blob Storage CSI driver

This driver allows Kubernetes to access Azure Storage - Blobs.

[Guide](../guides/volume-mounts/index.md) - [Radix config reference](../radix-config/index.md#volumemounts-detailed)

## Azure Key Vault integration

Azure Key Vault secrets, keys and certificates can be used in Radix as secrets. Once configured, they are available in replicas of Radix application as environment variables and files.

[Guide](../guides/azure-key-vaults/index.md) -
[Radix config reference](../radix-config/index.md#azurekeyvault)

Key Vault secret, keys and certificates are listed as variables in web console, including version information.

[Guide](../guides/azure-key-vaults/index.md#azure-key-vault-secret-certificate-and-key-versions)

Autorotation of secrets

[Guide](../guides/azure-key-vaults/index.md#autorotation-of-secrets)

## Azure Workload Identity

Some workloads (component or job replicas) running in Radix require credentials (JWT access tokens) for an Azure AD app registration or user-assigned managed identity to access Azure AD protected resources, like MS Graph, Key Vaults, Storage Accounts or Azure SQL Databases. Credentials for such workloads can be acquired using the OAuth 2.0 client credentials flow. The client credentials flow permits a workload to use its own credentials to access protected resources instead of impersonating a user. Credentials can be acquired by using either a shared secret, a certificate or with federated credentials.

[Guide](../guides/workload-identity/index.md) -
[Radix config reference](../radix-config/index.md#identity-detailed)

## Backup

Application configuration is backed up every hour using Velero and that backup is stored in the Azure Storage account.

## Auto build and/or deploy on GitHub commit

Continuous integration/deployment (CI/CD), using a GitHub Webhook, secured by a deploy key and a webhook secret.

[Doc](../start/radix-concepts/index.md#continuous-integration-and-deployment) - [Guide](../guides/build-and-deploy/index.md)

### Workflows

It is possible to use, for instance Git Flow or Trunk-based development. Radix gives us a couple of tools to shape our workflow: branch-environment mapping and deployment promotion.

[Doc](../start/workflows/index.md)

## Build and deploy pipeline

The most used pipeline is the build and deploy pipeline, which builds the application and deploys the resulting image(s).

[Guide](../guides/build-and-deploy/index.md)

## Deploy only pipeline

Another pipeline is the deploy only pipeline, which deployes a already built image.

[Guide](../guides/deploy-only/index.md) - [Radix config reference](../guides/deploy-only/index.md#the-radixconfigyaml-file)

### AD Service Access Token

In order to run a deploy-only pipeline job, Azure service principals Azure AD app registration or user-assigned managed identity can be used.

[Guide](../guides/deploy-only/index.md#entra-id-service-principal)

## Promote pipeline

Promote a deployment to another or the same environment.

[Guide](../guides/deployment-promotion/index.md#promote-to-another-environment)

### Rollback to any version (as part of Promote)

It is easy to rollback to an earlier version, using the promote pipeline (yes, it should have been called demote - or rollback)

[Guide](../guides/deployment-promotion/index.md#promote-an-old-deploymentrollback)

## Build secrets

Named values, entered in the Radix console, passed as arguments to a Dockerfile build operation.

[Guide](../guides/build-secrets/index.md) -  [Radix config reference](../radix-config/index.md#secrets-build)

## Certificates, TLS certificates

Only HTTPS traffic is allowed in to the application. TLS certificates are automatically managed by Radix, except for custom external aliases.

[Doc](../docs/topic-runtime-env/index.md#traffic)

### Custom certificate

Managing your own certificate is possible. Adding the certificate information to your application is done using the Radix Console

[Guide](../guides/external-alias-certificate/index.md)

## Component and/or Environment stop/start/restart

Stop, Scale, Reset and Restart of a running component or all components in an environment can be done in the Web console.

[Guide](../guides/component-start-stop-restart/index.md)

## Command Line (Radix CLI)

Radix offers a command line interface - Radix CLI, which uses the command rx.

[Docs](../docs/topic-radix-cli/index.md)

## Container logs in Radix console and Radix CLI

Container logs can be accessed using Radix Web Console or Radix CLI.

[Docs](../docs/topic-logs/index.md)

## Code editor integrations - radixconfig.yaml schema validation

Enable auto-completion and schema validation for `radixconfig.yaml` in VS Code and Jetbrains IDEs.

[Guide](../docs/topic-code-editor-integration/index.md)

## Cost calculation

Cost calculation is based on the total time the replicas(containers) belonging to an application has been running, and how much CPU and memory the replicas requested.

[Doc](../docs/topic-cost/index.md#how-is-the-cost-calculated)

## DNS aliases

Each application can have one specific component in one specific environment set as the default alias.

[Doc](../docs/topic-domain-names/index.md#app-default-alias) - [Radix config reference](../radix-config/index.md#dnsappalias)

## External alias 

It is possible to have multiple custom DNS aliases (i.e. to choose your own custom domain) for the application.

[Doc](../docs/topic-domain-names/index.md#external-alias) [Guide](../guides/external-alias/index.md) - [Radix config reference](../radix-config/index.md#dnsexternalalias)

## Egress rules

An egress configuration can define rules for outbound traffic from a Radix application.

[Guide](../guides/egress-config/index.md) - [Radix config reference](../radix-config/index.md#egress)

## Enable/disable components

Components can be enabled or disabled for all or only certain environments.

[Guide](../guides/enable-and-disable-components/index.md) -
[Radix config reference](../radix-config/index.md#enabled)

## Environment(s)

[Doc](../start/radix-concepts/index.md#environment)

### Environment variables

[Doc](../docs/topic-runtime-env/index.md#environment-variables) - [Guide](../guides/environment-variables/index.md)

### Multiple environments

[Doc](../start/workflows/index.md#branches-mapped-to-different-environments)

## Horizontal autoscaling

Number of replicas can be used to horizontally scale.

[Radix config](../radix-config/index.md#horizontalscaling)

## Job manager

[Guide](../guides/jobs/job-manager-and-job-api.md) - [Radix config reference](../radix-config/index.md#jobs)

## Job batches

[Guide](../guides/jobs/configure-jobs.md)

## Jobs

[Guide](../guides/jobs/index.md)

## Kubernetes Cluster node autoscaling

For modern application development in Kubernetes and in Radix it is preferred to create applications that scales horizontally rather than vertically.

[Guide](../guides/resource-request/index.md#autoscaling)

## Advanced autoscaling using KEDA

Support for advanced autoscaling enabled, KEDA triggers. Scaling of pods based on messages in a Azure Service Bus, or based on a CRON Schedule, as well as resource metrics  (CPU/Memory). If you are using a non-resource trigger, we also support scaling to 0 replicas! 

[Radix config reference](../radix-config/index.md#horizontalscaling)

## Monorepo

It is possible to have multiple Radix applications, using the same GitHub repository, also known as monorepo software development strategy.

[Guide](../guides/monorepo/index.md)

## Monitoring and metrics

Prometheus and Grafana are the main tools provided in Radix for analytics and monitoring visualisation.

[Guide](../guides/monitoring/index.md) - [Doc](../docs/topic-monitoring/index.md) - [Radix config reference](../radix-config/index.md#monitoring) and [config reference](../radix-config/index.md#monitoringconfig)

## Sub-pipelines (Tekton)

After "Build components" step (if it does not exist - after "Prepare pipeline" step), the step "Run sub-pipeline" runs optional sub-pipeline. Using the Tekton CI/CD framework.

[Doc](../start/radix-concepts/index.md#sub-pipeline) [Guide](../guides/sub-pipeline/index.md) - [Tekton documentation](https://tekton.dev/docs/pipelines/pipelines/)

## Pipeline status badges

A pipeline status badge shows the status of the latest pipeline job of a specific type in a specific environment. Status is one of success, failing, stopped, pending or running.

[Guide](../guides/pipeline-badge/index.md)

## Private container image repositories

When using a Deploy only strategy, a private image is often used.

[Guide](../guides/deploy-only/index.md#the-radixconfigyaml-file) - [Radix config reference](../radix-config/index.md#privateimagehubs)

## Probes, monitoring container liveness

Radix uses readiness probe to minimize this downtime as close to zero as possible.

[Doc](../docs/topic-rollingupdate/index.md#readiness-probe)

## Replica

A replica is a running instance of a component. As a normal process, it can write to the standard output (stdout), which is made available for inspection by Radix.

[Doc](../start/radix-concepts/index.md#replica)

## Resource request 

`resources` is used to ensure that each container is allocated enough resources to run as it should.

[Guide](../guides/resource-request/index.md)

## Rolling updates

Radix aims to support zero downtime application re-deployment by utilising Kubernetes' rolling update and readiness probe features.

[Doc](../docs/topic-rollingupdate/index.md)

## Runtime secrets

Secrets are made available to components as environment variables

[Doc](../start/radix-concepts/index.md#secret)

## Git Submodules

Submodules is a native git feature which enables git repositories within other git repositories.

[Guide](../guides/git-submodules/index.md)

## Vulnerability scanning

Component and job images are scanned with Trivy after each deployment and on a daily schedule. Results are shown in the web console and are available through the Radix CLI.

[Doc](../docs/topic-vulnerabilities/index.md) - [Radix CLI](../docs/topic-radix-cli/index.md#get-vulnearbility-scan-reports)

## Web console (dashboard)

[Radix Web Console](https://console.radix.equinor.com/)
