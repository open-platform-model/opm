---
title: "Quickstart"
description: "Create a module from a template and render it, then deploy a published module to a local kind cluster."
type: tutorial
weight: 10
---

In this quickstart, we create a module with the `opm` CLI and render it on our machine. Then we deploy a published module to a local kind cluster, change it, and remove it again. It takes about fifteen minutes.

The quickstart has three parts:

- **Set up** (step 1) configures the CLI.
- **The module** (steps 2 to 4) runs on your machine only. You can stop after step 4 if you only want to see what a module is.
- **The instance** (steps 5 to 9) deploys a published module to a cluster.

## Before you begin

- The `opm` CLI, [v{{opm:cli.version}}](https://github.com/open-platform-model/cli/releases/tag/v{{opm:cli.version}}). See [Install the CLI](/docs/start/install-the-cli/).
- Network access to `ghcr.io`, where the OPM templates, catalogs and modules are published.
- For steps 6 to 9: [kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation) v0.33.0, [Docker](https://docs.docker.com/get-started/get-docker/) or [Podman](https://podman.io/docs/installation) to run it, and [kubectl](https://kubernetes.io/docs/tasks/tools/).

## 1. Configure OPM

```sh
opm config init
```

The output should look similar to this:

```text
✔ Configuration initialized at /home/you/.opm

Created files:
  /home/you/.opm/config.cue

Validate with: opm config vet
```

`config.cue` tells `opm` where OPM publishes its templates, catalogs and modules. It sets no platform. Steps 3, 5 and 7 show which platform each render uses. See [Platforms and catalogs](/docs/concepts/platforms-and-catalogs/).

## 2. Create a module

```sh
opm module init example.com/modules/hello@v0
cd hello
```

The output of the first command should look similar to this:

```text
Scaffolded example.com/modules/hello@v0 from opmodel.dev/templates/standard@v2 v2.0.0

hello/                        Module directory
  components.cue
  cue.mod/module.cue
  identity/identity.cue
  module.cue

This module uses catalog 5 (opmodel.dev/catalogs/opm@v5): the Platform of your cluster must have it.

Validate it:  opm module vet hello
```

A module takes its building blocks from a catalog, and new modules use catalog 5. The note about the Platform does not concern this quickstart, because its cluster has no Platform. See [Platforms and catalogs](/docs/concepts/platforms-and-catalogs/).

The standard template holds one component, `web`: a web server with an exposed port. `module.cue` holds the configuration schema, the settings an instance can change, each with a type and a default:

```cue
#config: {
	// Container image
	image: res.#Image & {
		repository: string | *"nginx"
		tag:        string | *"1.29"
		digest:     string | *""
	}

	// Replica count
	replicas: int & >=1 | *1

	// Container/Service port
	port: int & >0 & <=65535 | *80

	// Kubernetes Service type
	serviceType: "ClusterIP" | "NodePort" | "LoadBalancer" | *"ClusterIP"
}
```

See [Modules and instances](/docs/concepts/modules-and-instances/).

## 3. Check the module

```sh
opm module vet .
```

The output should look similar to this:

```text
INFO m:hello: ✔ Identity conforms to #IdentityPackage  identity/identity.cue
INFO m:hello: ✔ Coordinates agree                 example.com/modules/hello@v0
INFO m:hello: ✔ Version matches path major        0.1.0
INFO m:hello: ✔ Values satisfy #config            debugValues
INFO m:hello: ✔ Module config valid
INFO Building synthetic instance "hello-debug" for module "hello"
INFO platform: module deps (opmodel.dev/catalogs/opm@v5 v5.0.0; generated module /home/you/.opm/cache/platforms/d75514d7…)
INFO m:hello-debug: ▸ web ← opmodel.dev/catalogs/opm/transformers/deployment-transformer@5.0.0
INFO m:hello-debug: ▸ web ← opmodel.dev/catalogs/opm/transformers/hpa-transformer@5.0.0
INFO m:hello-debug: ▸ web ← opmodel.dev/catalogs/opm/transformers/service-transformer@5.0.0
INFO m:hello: r:Deployment/default/hello-debug-web              ✓ valid
INFO m:hello: r:Service/default/hello-debug-web                 ✓ valid
INFO m:hello: ✔ Module valid (2 resources)
```

`opm module vet` checks the module's identity and version, and that its example values fit the configuration schema. Then it renders the module against the catalogs the module itself depends on, which the `platform: module deps` line names. Three transformers matched the `web` component. See [How matching works](/docs/concepts/how-matching-works/).

## 4. Render the module

```sh
opm module build .
```

The output should look similar to this, shortened:

```text
INFO Building synthetic instance "hello-debug" for module "hello"
INFO platform: module deps (opmodel.dev/catalogs/opm@v5 v5.0.0; generated module /home/you/.opm/cache/platforms/d75514d7…)
...
apiVersion: v1
kind: Service
metadata:
    name: hello-debug-web
    namespace: default
...
---
apiVersion: apps/v1
kind: Deployment
metadata:
    name: hello-debug-web
    namespace: default
spec:
    replicas: 1
...
```

To render a module on its own, `opm` creates a temporary instance named `hello-debug` from the module's example values. Two of the three transformers produced a Service and a Deployment. The HPA transformer produced nothing, because the template sets a fixed replica count.

> [!TIP]
> **You can stop here**
>
> This is the end of the module part. The rest of the quickstart deploys a module to a cluster.

## 5. Create an instance

Leave the module directory, and create an instance of the published module `web_app`:

```sh
cd ..
opm instance init shop opmodel.dev/modules/web_app -n default
```

The output should look similar to this:

```text
INFO Resolved opmodel.dev/modules/web_app -> v1 1.2.0 (highest major on core v1)
Values template: debugValues (module declares no initValues; review before deploying)
Initialized instance shop/
  cue.mod/module.cue
  instance.cue
  values.cue

Validate it:  opm instance vet shop/instance.cue
```

`web_app` is built the same way as `hello`: one `web` component with the same four settings. `opm instance init` fetched its newest release and wrote an instance named `shop` in the directory `shop/`. `cue.mod/module.cue` pins the module, `instance.cue` names the instance and its namespace, and `values.cue` holds the values to deploy with:

```cue
// Starting values from the module's debugValues, the author's test values.
// Review them before deploying.
package instance

values: {
	image: {
		repository: "nginx"
		tag:        "1.30.5"
		digest:     "sha256:0623fd2455fb2bb0bc2ba7038817adcf7805d0790f78af91de33389d50774385"
	}
	replicas:    1
	port:        80
	serviceType: "ClusterIP"
}
```

Check the instance:

```sh
opm instance vet shop/instance.cue
```

The output should look similar to this:

```text
INFO platform: instance deps (opmodel.dev/catalogs/opm@v5 v5.0.0; generated module /home/you/.opm/cache/platforms/d75514d7…)
INFO m:shop: ▸ web ← opmodel.dev/catalogs/opm/transformers/deployment-transformer@5.0.0
INFO m:shop: ▸ web ← opmodel.dev/catalogs/opm/transformers/hpa-transformer@5.0.0
INFO m:shop: ▸ web ← opmodel.dev/catalogs/opm/transformers/service-transformer@5.0.0
INFO m:shop: r:Deployment/default/shop-web                     ✓ valid
INFO m:shop: r:Service/default/shop-web                        ✓ valid
INFO m:shop: ✔ Instance valid (2 resources)
```

An instance renders against a platform. There is no cluster yet, and no kube context, so `opm` generated one from the catalogs `shop/cue.mod/module.cue` pins, which the `platform: instance deps` line names. With a kube context, `opm instance vet` first looks for the cluster's Platform, and falls back to these catalogs with a warning when it finds none. See [Modules and instances](/docs/concepts/modules-and-instances/).

> [!NOTE]
> **Deploying your own module**
>
> `opm instance init` works with published modules. To deploy the module from part 2 the same way, publish it first. See [Publish a module](/docs/authoring/publish-a-module/).

## 6. Create a cluster

```sh
kind create cluster --name opm-quickstart
opm controller install --crds-only
```

The output of the second command should look similar to this:

```text
INFO r:CustomResourceDefinition/moduleinstances.opmodel.dev  + created
INFO r:CustomResourceDefinition/modulepackages.opmodel.dev  + created
INFO r:CustomResourceDefinition/platforms.opmodel.dev  + created
INFO r:CustomResourceDefinition/transformerregistrations.opmodel.dev  + created
✔ opm-controller CRDs (v{{opm:opm-controller.version}}) installed from module {{opm:opm-controller-module.version}}, carried in this CLI
```

`opm` records what it deploys in a ModuleInstance resource, so the cluster needs the OPM resource definitions. No controller runs. See [Who owns an instance](/docs/concepts/who-owns-an-instance/).

## 7. Deploy the instance

```sh
opm instance apply shop/instance.cue
```

The output should look similar to this, shortened:

```text
WARN cluster Platform not used (no Platform CR in the cluster) — rendering against the instance's own deps
INFO platform: instance deps (opmodel.dev/catalogs/opm@v5 v5.0.0; generated module /home/you/.opm/cache/platforms/d75514d7…)
...
INFO m:shop: applying 2 resources
INFO m:shop: r:Service/default/shop-web                        + created
INFO m:shop: r:Deployment/default/shop-web                     + created
INFO m:shop: applied 2 resources successfully (2 created)
✔ Instance applied
```

Check the instance:

```sh
opm instance status shop -n default
```

The output should look similar to this:

```text
Instance:    shop
Version:    v1.2.0
Owner:      cli
Namespace:  default
Status:     Ready
Resources:  2 total (2 ready)

KIND         NAME       COMPONENT   STATUS    AGE
Deployment   shop-web   web         Ready     7s
Service      shop-web   web         Applied   7s
```

Right after the apply, the Deployment can show `NotReady` while the image is pulled and its pods start. While the instance is `NotReady`, `opm instance status` exits with code 2. Run the command again after that.

The cluster has no Platform, so `opm` warned and rendered against the instance's own catalogs, as in step 5. `opm instance apply` does not create a Platform; only `opm controller install` seeds one, and not with `--crds-only` or `--skip-platform`. Until the cluster has one, every apply and diff warns the same way. See [Platforms and catalogs](/docs/concepts/platforms-and-catalogs/).

## 8. Change the instance

First, make a mistake. In `shop/values.cue`, set `replicas: 0`, and check the instance:

```sh
opm instance vet shop/instance.cue
```

The output should look similar to this, shortened:

```text
ERRO render failed: 1 issue

values.replicas: 0 is out of bounds, want >=1
    > shop/values.cue:11:15
    > opmodel.dev/modules/web_app@v1.2.0 module.cue:40:25
```

The module's configuration schema allows one replica or more, so `opm` refuses the value before anything reaches the cluster.

Now set `replicas: 3`, and compare the instance with what runs in the cluster:

```sh
opm instance diff shop/instance.cue
```

The output should look similar to this, shortened:

```text
1 modified

--- Deployment/shop-web (default) [modified]

spec.replicas
± value change
- 1
+ 3
```

Apply the change:

```sh
opm instance apply shop/instance.cue
```

The output should look similar to this, shortened:

```text
INFO m:shop: r:Service/default/shop-web                        = unchanged
INFO m:shop: r:Deployment/default/shop-web                     ~ configured
INFO m:shop: applied 2 resources successfully (1 configured, 1 unchanged)
✔ Instance applied
```

Only the Deployment changed, and the Service stayed as it was.

## 9. Clean up

```sh
opm instance delete shop -n default --yes
kind delete cluster --name opm-quickstart
```

The output of the first command should look similar to this:

```text
INFO m:shop: deleting resources in namespace "default"
INFO m:shop: r:Deployment/default/shop-web                     - deleted
INFO m:shop: r:Service/default/shop-web                        - deleted
INFO m:shop: the cluster accepted the delete of every resource; one with a finalizer stays until that finalizer is removed
✔ Instance deleted
```

`opm instance delete` removes the objects the instance recorded, then the ModuleInstance resource itself. It keeps PersistentVolumeClaims unless you pass `--delete-data`; this instance has none. `--yes` skips the confirmation prompt; without it, `opm` asks before it deletes. See [Deletion and pruning](/docs/operating/deletion-and-pruning/).

## What you built

We created a module from the standard template, checked it and rendered it on our machine. Then we created an instance of a published module and deployed it to a kind cluster. We had a bad value refused, changed the Deployment from one replica to three, and removed everything the instance created.

## Next steps

- [What OPM is](/docs/start/what-is-opm/)
- [Your first module](/docs/authoring/your-first-module/)
- [Publish a module](/docs/authoring/publish-a-module/)

<!-- Tested end to end on 2026-12-17 with the released opm v1.0.0-beta.19 (linux-amd64 archive from the GitHub release, checksum verified; it carries opm-controller v1.0.0-beta.13 from module 0.2.2), the templates at 1.0.7, web_app 1.1.0 on core v1, catalogs/opm v4.9.0 from GHCR, kind v0.33.0 with its default node image (Kubernetes v1.37.0) and kubectl v1.37.4, in a fresh home directory, with no registry overrides. The cluster had another name than opm-quickstart; nothing else differed from the commands on this page. Step 9 ran with `--yes`. Run again on 2026-12-21 with the released opm v1.0.0 (it carries opm-controller v1.0.0 from module 1.0.0), the same template, web_app and catalog versions, kind v0.33.0 (Kubernetes v1.37.0) and kubectl v1.38.0, in a fresh home directory, with no registry overrides, on a cluster that already ran the full controller and had a Platform. Every step passed. Because of that cluster, step 6 printed `= unchanged` for each CRD, and steps 5 and 7 rendered against the cluster Platform, so step 7 printed no `WARN cluster Platform not used` line. Steps 6 and 9 did not create or delete the cluster. Run again on 2026-12-26 with the released opm v1.6.0 (it carries opm-controller v1.6.0 from module 1.6.0), the standard template at 2.0.0, web_app 1.2.0, catalogs/opm v5.0.0, kind with Kubernetes v1.37.0, in a fresh home directory, with no registry overrides, on a cluster that the page creates and deletes. Every step passed. Every output on this page is from that run, with timestamps removed; the generated-module hash in steps 3, 4, 5 and 7 is shortened. The module scaffold and web_app pin the same catalog build, so all four steps print the same hash. The `opm instance status` shown ran after the Deployment finished its rollout; right after an apply it can show the Deployment NotReady, and then it exits 2. `opm controller install --crds-only` needs no registry: it also worked with a registry that could not answer. The page names the cli, the controller and the controller module through placeholders that the docs site fills; the template, catalog and web_app versions in the outputs are numbers and go stale. web_app declares no initValues, so init prints the debugValues line in step 5; if web_app gains initValues, update that line and the values.cue listing. Re-run every step and update the outputs when a release that this page shows changes. -->
