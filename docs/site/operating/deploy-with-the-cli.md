---
title: "Deploy a module with the CLI"
description: "Install a module on a cluster with the opm command and watch it come up."
type: tutorial
weight: 10
---

<!-- Open with the end result: a running copy of the published module `opmodel.dev/modules/web_app@v1` (nginx behind a ClusterIP Service) on a local kind cluster, deployed as the instance `hello` in namespace `hello` with `opm instance apply`. The reader ends with a Deployment `hello-web` running two replicas, a Service `hello-web`, and a ModuleInstance `hello` that records both, with `spec.owner: cli`. No controller runs at any point. Name the result in one sentence, then start.

Source warnings for the author: `cli/QUICKSTART.md` is stale. Its examples `examples/instances/jellyfin`, `garage` and `mc_java_fleet` no longer exist, and its import `opmodel.dev/core/v1alpha1/modulerelease@v1` is the retired v1 shape. The only example left is `cli/examples/instances/podinfo`, which imports a `testing.opmodel.dev` fixture module and is not fit for public docs. `opm-kind-demo/QUICKSTART.md` pins an alpha release of the controller and an older Platform shape (`filter.range`); use it only for the kind cluster step, never for versions. Resource names follow the core default `<instance>-<component>`, so the instance name `hello` and component `web` give `hello-web`.

Check against: modules/web_app/module.cue, modules/web_app/components.cue, modules/web_app/identity/identity.cue, core/src/component.cue, cli/examples/instances/podinfo/instance.cue -->

## Before you begin

<!-- Exact tools and versions, as links, nothing explained:
- The `opm` CLI v1.0.0-beta.2, the release binary archive `opm-<os>-<arch>.tar.gz` from the open-platform-model/cli GitHub releases, checked against the release's `checksums.txt`. GitHub's "latest" release for open-platform-model/cli resolves to v0.6.0, and every current CLI release (v1.0.0-beta.1 and v1.0.0-beta.2) is marked Pre-release (checked 2026-09-30), so link the tag, not a "latest" URL. Verify: the archive extension and the current release at publish time. Building from source needs Go 1.26 (go.mod says `go 1.26.0`; the QUICKSTART's "Go 1.25+" is stale).
- kind, and Docker for kind to run on.
- kubectl.
- CUE v0.17 or newer (`cue`). The CLI never runs `cue`, but the instance module's dependencies are written into `cue.mod/module.cue` by `cue mod tidy` in step 4. Verify: that no `opm` command populates an instance module's dependencies.
- Network access to ghcr.io. The modules, core and catalogs are public there, no login needed.

Check against: cli/.goreleaser.yml, cli/release-please-config.json, cli/.release-please-manifest.json, cli/go.mod, cli/QUICKSTART.md -->

## 1. Initialize the CLI configuration

<!-- Run `opm config init`. Show its output: "Configuration initialized at ~/.opm", the one created file (`~/.opm/config.cue`) and the line "Validate with: opm config vet". Then run `opm config vet` and show its two check lines: "Config file found" and "Config schema validation passed". A reader with a `~/.opm/platform/` left from an earlier release also sees a warning that no command reads it any more; they can pass it with `--platform ~/.opm/platform` or delete it.

One line on why: `config.cue` maps `opmodel.dev` to `ghcr.io/open-platform-model`, so no `OPM_REGISTRY` export is needed for `opm`. Init writes no platform: every render in this tutorial takes `--platform <dir>` if given, else the cluster's Platform named `cluster`, else a platform generated from the instance package's own `cue.mod/module.cue` pins. Link the concept page "Platforms and catalogs".

Check against: cli/internal/cmd/config/init.go, cli/internal/cmd/config/vet.go, cli/internal/config/templates.go, cli/internal/config/resolver.go, cli/internal/platform/resolve.go -->

## 2. Create a kind cluster

<!-- Run `kind create cluster --name opm-tutorial`. Show kind's creation output ending with the hint to run `kubectl cluster-info --context kind-opm-tutorial`. The new context becomes kubectl's current context, and `opm` uses the kubeconfig's current context unless `--context` or `OPM_CONTEXT` says otherwise. Do not use `task cluster:create` from the CLI repository: it needs a checkout of that repository.

Check against: cli/internal/config/templates.go, cli/Taskfile.yml, opm-kind-demo/Taskfile.yml -->

## 3. Install the ModuleInstance CRD

<!-- Run `opm controller install --crds-only`. Show the output as `opm` v1.0.0-beta.19 prints it, without timestamps: one `INFO r:CustomResourceDefinition/<name>.opmodel.dev  + created` line per CRD (moduleinstances, modulepackages, platforms and transformerregistrations, in that order), then "✔ opm-controller CRDs (v1.0.0-beta.13) installed from module 0.2.2, carried in this CLI" (from the recorded quickstart run, 2026-12-17). On the page, write the controller version as `v{{opm:opm-controller.version}}`, as the quickstart does. The command needs no registry access: the module is carried in the CLI (checked on 2026-12-17 with a registry that could not answer). Verify: one line per CRD (moduleinstances, modulepackages, platforms and transformerregistrations, all under opmodel.dev) and the count.

One line on why: `opm instance apply` records what it deployed in a ModuleInstance, so the CRD must exist first. Without it, apply stops with "ModuleInstance CRD not found — run 'opm controller install --crds-only'". This installs no controller and creates no Platform. Link the concept page "Who owns an instance".

Check against: cli/internal/cmd/controller/install.go, cli/internal/controller/install.go, cli/internal/controller/plan_install.go, cli/internal/inventory/gates.go -->

## 4. Write an instance file

<!-- Create a directory `hello`, run `cue mod init` in it, and write two files, mirroring the layout of `cli/examples/instances/podinfo`:

`instance.cue`: `package hello`, imports `core "opmodel.dev/core@v2"` and `web_app "opmodel.dev/modules/web_app@v1"`, embeds `core.#ModuleInstance`, sets `metadata: {name: "hello", namespace: "hello"}` and `#module: web_app`.

`values.cue`: `package hello` and `values: replicas: 2`. The module's `#config` also takes `image`, `port` and `serviceType`, all with defaults.

Then run `CUE_REGISTRY='opmodel.dev=ghcr.io/open-platform-model,registry.cue.works' cue mod tidy` and show the resulting `deps` block of `cue.mod/module.cue`: `opmodel.dev/modules/web_app@v1`, `opmodel.dev/core@v2` and `opmodel.dev/catalogs/opm@v4`. Verify: the module path to give `cue mod init` (for example `example.com/hello`), whether `tidy` resolves the prerelease-only `core@v2` line, and the published `web_app` version (identity says 1.0.5; an unreleased deps bump may have moved it).

One line on why: `metadata.namespace` is required, and `values` must satisfy the module's `#config`. Link the concept page "Modules and instances".

Check against: core/src/module_instance.cue, modules/web_app/module.cue, modules/web_app/cue.mod/module.cue, cli/examples/instances/podinfo/instance.cue, cli/examples/instances/podinfo/values.cue, cli/examples/cue.mod/module.cue -->

## 5. Render the instance

<!-- Run `opm instance build ./instance.cue` from the `hello` directory. `values.cue` beside it is loaded automatically. Show a trimmed YAML excerpt: the Deployment `hello-web` in namespace `hello` with `replicas: 2`, and the Service `hello-web`, each carrying the labels `module-instance.opmodel.dev/name: hello`, `module-instance.opmodel.dev/uuid` and `app.kubernetes.io/managed-by: opm-cli`. Verify: the exact label set on the rendered objects.

Also show the two log lines above the YAML: the warning "cluster Platform not used (no Platform CR in the cluster) — rendering against the instance's own deps" and the provenance line "platform: instance deps (opmodel.dev/catalogs/opm@v4 <version>; generated module <home>/.opm/cache/platforms/<hash>)".

One line on why: build reads the cluster only to find its Platform, and never fails because of it. The kind cluster has none, so it warns and renders against the catalogs the instance pins (`--offline` skips the lookup). Mistakes in values surface here, before anything reaches the cluster.

Check against: cli/internal/cmd/instance/build.go, cli/internal/cmd/instance/cluster.go, cli/internal/platform/resolve.go, cli/internal/workflow/render/render.go, cli/internal/cmdutil/flags.go, core/src/transformer.cue -->

## 6. Apply the instance

<!-- Run `opm instance apply ./instance.cue --create-namespace`. Show the output: the same warning and `platform: instance deps (...)` line as step 5, `namespace "hello" created`, one line per resource (`r:Deployment/hello/hello-web` and `r:Service/hello/hello-web`, each "created"), "applied 2 resources successfully (2 created)", and last "Instance applied". Verify: the order of these lines in a real run.

One line on why: the warning is expected, because step 3 created no Platform. Apply writes the ModuleInstance `hello` with `spec.owner: cli` and the two resources in `status.inventory`. It creates no Platform (only `opm controller install` without `--crds-only` or `--skip-platform` seeds one), so every later apply on this cluster warns the same way. Link the concept page "Who owns an instance".

Check against: cli/internal/cmd/instance/apply.go, cli/internal/workflow/apply/apply.go, cli/internal/workflow/render/env.go, cli/internal/platform/resolve.go, cli/internal/platform/cluster.go, cli/internal/output/styles.go -->

<!-- Note after step 6, as a short `:::note[Clusters without the controller]` admonition:

A cluster without the controller runs basic modules only. No provider is ever registered there, so a module with a provider-fulfilled trait, such as the catalog's backup trait, is refused with the hint "a provider-fulfilled contract has no provider on this platform: install one, pass --platform <dir> with a platform that carries one, or pass --skip-unprovided to render the rest". `--skip-unprovided` renders the rest: it skips only contracts nothing on the platform provides and warns on each, for example `component "db": skipped provider-fulfilled trait "<fqn>" (no provider on this platform)`. A skipped resource leaves its whole component unrendered. Apply records the skips on the ModuleInstance in the annotation `module-instance.opmodel.dev/skipped-contracts`, and the next apply that skips nothing clears it. The flag also works on `opm instance build`, `vet` and `diff` and on `opm module build`, `vet` and `apply`, and is refused for a controller-managed instance.

Check against: cli/internal/cmdutil/flags.go, cli/internal/workflow/render/skipped.go, cli/internal/workflow/render/validation.go, cli/internal/inventory/cr.go, cli/internal/workflow/apply/thineditor.go, core/SPEC.md (section 3.1, #Component) -->

## 7. Check the running instance

<!-- Run `opm instance status hello -n hello`. Show the header lines `Instance: hello`, `Version:`, `Owner: cli`, `Namespace: hello`, `Status:` and `Resources: 2 total (2 ready)`, then the resource table. Follow with `kubectl get deployment,service -n hello` to show the same two objects through kubectl, and `kubectl get moduleinstance hello -n hello` to show the record. Verify: the Status value once both replicas are ready.

Check against: cli/internal/cmd/instance/status.go, cli/internal/kubernetes/status.go, cli/internal/workflow/query/status.go -->

## 8. Delete the instance

<!-- Run `opm instance delete hello -n hello --yes` (`--force` is a deprecated alias on this command). Show the "deleted" line for each resource and the final "Instance deleted". The ModuleInstance goes last, after both resources. Then run `kubectl delete namespace hello`: a namespace made by `--create-namespace` is not in the inventory, so `opm instance delete` leaves it. End with `kind delete cluster --name opm-tutorial`.

One line on why: the CLI manages this instance, so the CLI deletes its resources itself. Deleting the ModuleInstance with kubectl instead would leave both resources running. Link the concept page "Deletion and pruning".

Check against: cli/internal/cmd/instance/delete.go, cli/internal/kubernetes/delete.go, cli/internal/kubernetes/client.go -->

## What you built

<!-- Two or three sentences: a published module, rendered on your machine against the catalogs the instance pins and applied by the CLI, with its inventory recorded in a ModuleInstance the CLI owns. Nothing in the cluster reconciled it: it changed only when you ran `opm`, and it would stay as deployed until the next `opm instance apply`.

Check against: cli/README.md, opm-controller/internal/reconcile/moduleinstance.go -->

## Next steps

<!-- Three links at most: the concept page "Who owns an instance", the how-to guide "Install the controller", and the reference page "CLI Reference".

Check against: cli/internal/inventory/ownership.go, cli/internal/cmd/controller/install.go, cli/internal/cmd/root.go -->
