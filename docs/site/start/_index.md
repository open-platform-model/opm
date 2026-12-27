---
title: "Start here"
description: "New to OPM? See what it is, install it, try it, and learn how it works."
weight: 1
---

Open Platform Model (OPM) describes an application once, checks your settings against that description, and turns the two into Kubernetes objects. This page follows one small web app, `web_app`, from its description to a running cluster. The [Quickstart](/docs/start/quickstart/) deploys the same app under the same name, `shop`.

## One app, from its description to the cluster

{{< opm/module-to-cluster >}}

1. **An author describes the app.** The description is a module. It says what the app is made of and which settings you may change, each with a rule.
1. **You fill in values.** You write an instance: which module, your values, a name and a namespace. A value that breaks a rule of the module is refused here, before any part of the app reaches the cluster.
1. **The platform decides the objects.** The platform is the set of catalogs a cluster uses. Their rules turn each part of the app into Kubernetes objects, so the people who run the cluster make this choice.
1. **It runs.** The `opm` CLI or the OPM controller applies the objects and records them in the cluster. From there on they are ordinary Kubernetes objects.

[What OPM is](/docs/start/what-is-opm/) explains each step.

## Where each piece lives

{{< opm/where-things-live >}}

Modules and catalogs are published to an OCI registry, the kind that holds your container images. You need no controller to start: the CLI renders on your machine and applies to the cluster. To apply, the cluster needs one thing from OPM, the `ModuleInstance` CRD, where the CLI records what it applied (`opm controller install --crds-only`). The people who run a cluster choose its platform. A new cluster has none, and you can start on it all the same. See [Deploy a module with the CLI](/docs/operating/deploy-with-the-cli/) and [Modules and instances](/docs/concepts/modules-and-instances/).

## Where to go next

- To understand how it works, read [What OPM is](/docs/start/what-is-opm/).
- To try it, follow the [Quickstart](/docs/start/quickstart/). It takes about fifteen minutes.
- To install OPM, see [Install the CLI](/docs/start/install-the-cli/) and [Install the controller](/docs/start/install-the-controller/).
- To look up a term next to the Kubernetes idea you know, use [OPM for Kubernetes users](/docs/start/opm-for-kubernetes-users/).
- To know its limits, read [What OPM does not do](/docs/start/what-opm-does-not-do/).
- To see where the project is heading, read [Where OPM is going](/docs/start/vision/).

## Release status

The library, the `opm` CLI, the controller, the catalog and the published modules are stable and follow semantic versioning: a breaking change is a new major version, except in a part of the catalog marked alpha, such as `backup`, which can change in any release. The catalog gets releases at two majors, `opmodel.dev/catalogs/opm@v5` for new modules and `opmodel.dev/catalogs/opm@v4` for modules that have not moved yet (see [Move to catalog 5](/docs/authoring/move-to-catalog-5/)). The next core schema, `opmodel.dev/core@v2`, is in beta, and the stable releases do not use it.
