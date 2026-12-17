---
title: Vulnerability Scanning
---

# Vulnerability Scanning

Radix scans the container images of all applications running on the platform for known vulnerabilities, using [Trivy](https://trivy.dev/latest/). The developer team is responsible for keeping their images up to date and free of critical vulnerabilities. See [Responsibility](../../start/responsibility/index.md) for the split between the platform and application teams.

All components and jobs are scanned immediately after a successful deployment. The scan is not limited to images built by Radix, and will also scan components and jobs using images from public registries.

Radix rescans all images on a daily schedule to detect and report new vulnerabilities.

## Viewing scan results

Aggregated scan results are displayed per component/job in the environment page.

![Scan Environment Overview](./scan-environment.png "Scan Environment Overview")

Click on a component or job to view detailed information about vulnerabilities and when the scan was performed. The component page lists each finding with its CVE identifier, severity, the affected package, and the version that fixes it (when one exists).

![Scan Component Details](./scan-component-details.png "Scan Component Details")

You can also get the report from the [Radix CLI](../topic-radix-cli/index.md#get-vulnearbility-scan-reports). Specify a component to get the full list of findings, and add `--fail-on-critical` to use it as a gate in your own automation:

```shell
rx get vulnerability --application your-app-name \
                     --environment your-env-name \
                     --component your-component-name \
                     --output json
```

## Why Radix reports more than GitHub Advanced Security

GitHub Advanced Security (Dependabot) analyzes the dependency manifests in your repository, such as `package.json` or `go.mod`. Radix scans the finished container image, which also contains the operating system packages of the base image (for example `openssl`, `curl`, or `libxml2`) and any tools installed in the `Dockerfile`. Most findings reported by Radix but not by GitHub come from these OS-level packages, and are fixed by updating the base image rather than your application code.

## Reproducing the scan locally

Radix uses Trivy, so you can get the same report on your own machine. Build the image, then scan it:

```shell
docker build . -t my-app:local
trivy image my-app:local
```

Trivy lists the vulnerable packages, the installed version, and the fixed version. Run the scan again after changing the `Dockerfile` to confirm the fix before you push. See the [Trivy installation guide](https://trivy.dev/latest/getting-started/installation/) if you do not have it installed.

:::tip
Add `--severity CRITICAL,HIGH` to focus on the findings that matter most, or `--ignore-unfixed` to hide findings that have no upstream fix yet.
:::

## Fixing vulnerabilities

Work through the findings in this order:

1. **Update the base image.** Most findings come from the base image. Move to the latest tag of a currently supported release line, and avoid end-of-life tags, which are no longer rebuilt and accumulate vulnerabilities over time.
2. **Upgrade the OS packages.** Base images are rebuilt periodically, but there is often a gap between a fix being published and the image being rebuilt. Upgrading packages in your own `Dockerfile` closes that gap. For an Alpine-based image:

   ```dockerfile
   FROM docker.io/nginx/nginx-unprivileged:stable-alpine

   USER root
   RUN apk update \
     && apk upgrade --no-cache
   USER 101
   ```

   For a Debian or Ubuntu-based image:

   ```dockerfile
   USER root
   RUN apt-get update \
     && apt-get upgrade -y \
     && rm -rf /var/lib/apt/lists/*
   USER 1001
   ```

   Remember to switch back to a non-root user afterwards, as described in [Users in containers](../../guides/docker-useradd/index.md).
3. **Remove what you do not need.** Packages and modules that are not used by your application still count. Remove them, or use a slimmer base image and [multi-stage builds](../topic-docker/index.md) so build tools do not end up in the runtime image.
4. **Update application dependencies.** Findings in your own dependencies, such as npm or pip packages, are fixed by updating the dependency in your repository.
5. **Rebuild and redeploy.** The daily rescan does not rebuild your image. Fixes in a new base image only take effect after you build and deploy a new version of your application.

Some findings have no fix available yet. These show an empty *Fixed Version* in the report. There is nothing to do until the upstream maintainers publish a fix; the daily rescan will keep reporting them until your image is rebuilt with the fixed version.
