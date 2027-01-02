---
title: "What OPM does not do"
description: "The Helm and Kubernetes features OPM has no counterpart for, and what it has instead."
type: reference
weight: 41
---

This page lists the systems a Kubernetes or Helm user may expect that the Open Platform Model (OPM) does not have. Each row names the nearest Helm or Kubernetes feature and what OPM has in its place. The rows follow the order you meet them: authoring a module, deploying and deleting an instance, then the platform. Each term's definition is in the [Glossary](/docs/reference/glossary/). A row marked **Direction** has a note under [Direction](/docs/start/what-opm-does-not-do/#direction) naming an enhancement whose design covers some or all of it.

| System | Nearest Helm or Kubernetes feature | What exists today |
| --- | --- | --- |
| Lifecycle hooks ([**Direction**](/docs/start/what-opm-does-not-do/#lifecycle-hooks)) | Helm hooks, a template annotated `helm.sh/hook` such as `pre-install`, and `helm test`. | A module cannot declare anything to run before or after an install, upgrade or delete. A Job in a module is applied with the other objects, and no other object is held back until it finishes. `opm instance apply --wait` waits for it after everything is applied, and ends with an error when it fails. No command runs tests against a deployed instance. A container's `preStopCommand` (`lifecycle.preStop`) and the `graceful-shutdown` trait (`terminationGracePeriodSeconds`) are Kubernetes container and pod settings, not OPM hooks. |
| Workflows ([**Direction**](/docs/start/what-opm-does-not-do/#workflows)) | Ordered steps with a wait between them, such as Argo CD sync waves or Argo Workflows. | A module cannot declare steps, order them or wait between them. A render produces one set of objects. `opm instance apply` applies CustomResourceDefinitions (CRDs) and Namespaces first and waits until each CRD is established, then the rest ordered by kind: ClusterRoles and class definitions such as StorageClass, then ConfigMaps, Secrets and Services, then workloads, and webhook configurations last. Objects of equal weight keep the order the render produced. The controller applies CRDs, Namespaces and ClusterRoles first and waits for them to become ready, then class definitions such as StorageClass, which it also waits for, then the rest. |
| Installing several modules as one release | An umbrella chart: subcharts under `dependencies` in `Chart.yaml`, installed as one release and switched by a `condition` or `tags` value. | OPM has nothing that installs several modules as one unit. An instance deploys one module, and `opm instance apply` and a `ModulePackage` each render one instance. Within a module, a CUE `if` on a value switches a component on or off. `spec.dependsOn` on a `ModulePackage` waits until other packages are applied, or, with `waitFor: Healthy`, until they work. Each package is still installed, upgraded and deleted on its own. |
| Signature verification of pulled modules ([**Direction**](/docs/start/what-opm-does-not-do/#signature-verification-of-pulled-modules)) | `helm install --verify` against a chart's provenance file, or `spec.verify` (cosign or Notation) on a Flux `OCIRepository`. | OPM verifies no signature on a module or catalog it pulls. When the controller, `opm instance init` or an `opm module` command given a published path fetches a module, it checks that the module's declared path and version match the ones requested. A module an instance package imports through `cue.mod` gets no check, and Flux's `spec.verify` covers only the artifact a `ModulePackage` reads, not what its instance imports. |
| Patching rendered objects | `helm install --post-renderer`, or Kustomize patches over rendered output, such as a Flux `HelmRelease`'s `postRenderers`. | OPM takes no patch for the rendered objects, and a `ModuleInstance` has no field for one. Before render, an instance package can set a component field the module's schema allows and leaves open. To change anything else, patch the output of `opm instance build` and apply it yourself. OPM records no such patch, and its next apply of that instance sets every rendered field back. With `spec.rollout.driftCorrection: Undo`, the controller does so without a new apply, and also removes what you added with `kubectl`. To keep the value that is in the cluster in single fields, name them on the object in the annotation `opmodel.dev/unmanaged-fields`: see [Undo hand edits](/docs/operating/undo-hand-edits/). That holds until the object is deleted. There are other exceptions. An apply leaves a Job alone when its render has not changed and Kubernetes refuses the update. It leaves an `opmodel.dev/keep` annotation that you set to `"true"` by hand where the module writes `"false"`. `opm instance apply` keeps the size of a bound PersistentVolumeClaim when the rendered size is smaller or the StorageClass does not allow expansion. The controller does not keep it when it applies a changed render: when Kubernetes refuses the rendered size, the controller applies nothing of that render. With `spec.rollout.forceConflicts` set to `true` and `spec.dataPolicy` set to `Delete`, it can instead delete the claim with its data and create it again. |
| Rollback | `helm rollback` to a stored revision, and `helm upgrade --rollback-on-failure` (formerly `--atomic`). | No command or field returns an instance to an earlier version. Nothing undoes a failed apply: a failed `opm instance apply` leaves the objects it already applied. A `ModuleInstance` spec holds one module version and one set of values. The controller's `status.history` records digests, and nothing replays them. To go back, apply the earlier version and values again. |
| Moving an instance between the CLI and the controller | Putting a release installed with `helm install` under a Flux `HelmRelease`. | OPM has no command that moves an instance from one owner to the other. `spec.owner` on a `ModuleInstance` records the owner, and every instance `opm instance apply` creates gets `cli`. The controller does not act on an instance the CLI owns. |
| Export to GitOps manifests ([**Direction**](/docs/start/what-opm-does-not-do/#export-to-gitops-manifests)) | `helm template --output-dir` to commit rendered manifests. | No command reads a deployed instance back out as files to commit. `opm instance build --split --out-dir <dir>` writes what an instance package renders, one file per object. That output carries no `ModuleInstance`, so OPM never prunes those objects. Files from an earlier build stay in `<dir>`. `opm platform pull` writes the cluster's platform module, not its instances. |
| Provider classes | A StorageClass or IngressClass: several implementations of one API, chosen per object, with a default. | A platform has at most one provider for each contract a catalog leaves to a provider (`fulfilment: "provider"`, such as the `backup` trait). A component cannot choose between providers. Two providers of one contract in a platform's registry are refused. `opm platform check` reports the contract as over-subscribed, and a CLI render against a platform directory fails with `OverSubscribedContractsError`. The controller sets the `Platform` Ready condition to False with reason `OverSubscribedContracts` and keeps the last platform that generated cleanly. CLI renders against that cluster go on using that one, and fail when there is none yet. The controller's own renders use it until the controller restarts. After that, it renders nothing until it accepts the `Platform`. A provider that registers itself through a `TransformerRegistration`, for a contract that already has a provider, is refused on that registration, and the platform stays as it is. Two majors of one catalog count as two providers when both provide the same contract. When they define the same contract keys, the refusal is `ContractCollisionsError`, or the reason `ContractCollisions` on the `Platform`. Majors 4 and 5 of the opm catalog share no contract key, so one platform can hold both. Kubernetes classes work as usual: a volume's `persistentClaim.storageClass` becomes the claim's `storageClassName`. |
| A model of the platform itself ([**Direction**](/docs/start/what-opm-does-not-do/#a-model-of-the-platform-itself)) | Kubernetes API discovery of a cluster's CRDs and classes, or a service catalog such as Backstage. | OPM models a platform only as far as rendering needs: the catalogs it admits, the version of each, and the contracts they define and require. `opm platform check` reports them. The `Platform` resource holds `type`, `registry` and `skewPolicy`, and nothing else about the cluster. `type` is a label that rendering does not consult. OPM does not describe a cluster's controllers, its APIs or the services it offers to teams. |

## Direction

<!-- Direction note rules: one note per row an enhancement's design covers, a NOTE alert titled Direction under an h3 named exactly as the row's System cell (the row links that h3's anchor), the enhancement's number and title, its status in the present tense, whether it covers the row fully or in part, no date, no promise, no decision or question numbers. A design that only touches a row gets no note: 0026 (two providers serving different catalog majors) for Provider classes, 0007 (side manifests do not patch rendered objects) for Patching. Each note links its entry on the site as /enhancements/NNNN/; the build fails on a link to an entry the section lacks. Check against: enhancements/INDEX.md and, for each entry a note names, its proposal.md, design.md and specs/<capability>/spec.md (the requirements) in enhancements/openspec/changes/<id>-<slug>/ (once the entry is archived, in enhancements/openspec/changes/archive/<date>-<id>-<slug>/) -->

Each note names an enhancement whose design covers some or all of one row above. An enhancement is a design, not a feature, and each note below describes design only.

### Lifecycle hooks

> [!NOTE]
> **Direction**
>
> Enhancement 0009, [Operational Primitives: Op, Action, Lifecycle, Workflow](/enhancements/0009/), is a draft, and none of its lifecycle design is built. It covers part of this row. Its design lets a module declare steps for nine fixed phases, from `pre-install` to `post-uninstall`, and plans each phase so that the CLI or the controller runs it one step at a time. A step that runs a command or a container and waits for it, in place of a Job that holds nothing back, depends on step kinds the design lists but does not define. It adds no command that runs tests against a deployed instance.

### Workflows

> [!NOTE]
> **Direction**
>
> Enhancement 0009, [Operational Primitives: Op, Action, Lifecycle, Workflow](/enhancements/0009/), is a draft, and none of its workflow design is built. It covers part of this row. Its design lets a module declare a named workflow of ordered steps, which runs only when someone invokes it by name. It leaves the render and the apply unchanged, so the rendered objects are still applied in the order the row describes, and nothing in it orders those objects the way sync waves do.

### Signature verification of pulled modules

> [!NOTE]
> **Direction**
>
> Enhancement 0023, [Artifact Provenance, Signatures and Platform Trust Policy](/enhancements/0023/), is a draft, and most of its design is open on purpose. It covers part of this row. Its design attaches signatures and build records to every module and catalog that OPM itself publishes, and checks every module and catalog a platform fetches, whoever published it, against that platform's trust policy before its content is used. The check applies only on a platform that declares a trust policy, and a failing artifact is refused by the controller but only reported by the CLI. Whether the check extends to an artifact's dependencies, such as the module an instance package imports through `cue.mod`, is undecided.

### Export to GitOps manifests

> [!NOTE]
> **Direction**
>
> Enhancement 0014, [Export a Deployed Instance as GitOps Manifests](/enhancements/0014/), is a draft, and no work on it has started. It covers part of this row. Its design adds a command that reads a deployed `ModuleInstance` and writes a directory to commit: the instance, its Namespace, the ServiceAccount that applies it, that account's RBAC and a `kustomization.yaml`. Unless it is forced, the command writes nothing when the published module no longer renders exactly what is deployed. It always refuses an instance rendered from local files. Whether it exports an instance the CLI owns, which is every instance `opm instance apply` creates, is undecided.

### A model of the platform itself

> [!NOTE]
> **Direction**
>
> Enhancement 0027, [Self-Service Kinds from Published Modules](/enhancements/0027/), is a draft, and no work on it has started. It covers one part of this row: the services a platform offers to teams. Its design lets a platform team bind a published module, its major version, an exact release and an update policy in one cluster-wide object, served as a Kubernetes kind that a team creates by supplying values alone. No enhancement designs a description of a cluster's controllers or APIs. [Where OPM is going](/docs/start/vision/) describes the vision for a platform model.

## See also

- [What OPM is](/docs/start/what-is-opm/): how the parts fit together, and why they are split the way they are.
- [OPM for Kubernetes users](/docs/start/opm-for-kubernetes-users/): each OPM term next to the closest Kubernetes or Helm idea.
- [Who owns an instance](/docs/concepts/who-owns-an-instance/): what `spec.owner` decides for an instance.
- [Controller conditions](/docs/diagnostics/controller-conditions/): what `Ready`, `Healthy` and `Drifted` mean on an instance the controller owns.
- [Wait until an app works](/docs/operating/wait-until-an-app-works/) and [Undo hand edits](/docs/operating/undo-hand-edits/): what the controller does about health and drift.
- [Deletion and pruning](/docs/operating/deletion-and-pruning/): what deleting an instance removes and what it leaves running.
- [Platforms and catalogs](/docs/concepts/platforms-and-catalogs/): what a platform declares, what a catalog supplies, and how a contract gets its provider.
- [The application model and the platform model](/docs/concepts/application-and-platform-models/): what OPM models about an application and about a platform.
