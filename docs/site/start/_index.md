---
title: "Start here"
description: "New to OPM? See what it is, install it, try it, and learn how it works."
weight: 1
---

Open Platform Model (OPM) is first and foremost an [application model](/docs/concepts/application-and-platform-models/). This page shows how its parts fit together, one picture at a time, and links to the page that explains each one.

## From module to running objects

{{< opm/module-to-cluster >}}

Read more: [What OPM is](/docs/start/what-is-opm/).

## Three roles, three artifacts

{{< opm/roles-and-artifacts >}}

Read more: [Platforms and catalogs](/docs/concepts/platforms-and-catalogs/), and why OPM splits the roles in [What OPM is](/docs/start/what-is-opm/).

## How a component becomes objects

{{< opm/component-to-objects >}}

Read more: [How matching works](/docs/concepts/how-matching-works/).

## Where things live

{{< opm/where-things-live >}}

Read more: [Deploy a module with the CLI](/docs/operating/deploy-with-the-cli/) and [Publish a module](/docs/authoring/publish-a-module/).

## Three ways to deploy

{{< opm/three-ways-to-deploy >}}

Read more: [Who owns an instance](/docs/concepts/who-owns-an-instance/) and [Controller Reference](/docs/reference/controller/).

## Release status

The Go library, the `opm` CLI and the controller are stable from version 1.0.0. They build on the core schema `opmodel.dev/core@v1`. The abstraction catalog and the published modules are stable too. The catalog has two majors that get releases: `opmodel.dev/catalogs/opm@v5`, which new modules use, and `opmodel.dev/catalogs/opm@v4`, for modules that have not moved yet. See [Move to catalog 5](/docs/authoring/move-to-catalog-5/). All of them follow semantic versioning: a breaking change is a new major version. A breaking change of the library, the CLI or the controller comes with a migration note in the release's changelog. A core change that would force a new major of the abstraction catalog needs the maintainers' approval.

The core schema `opmodel.dev/core@v2` is in beta. It ships versions `2.0.0-beta.N`, and the 1.0 releases do not use it.

A release status is not a contract level. A resource, trait or blueprint carries its own `apiVersion` (`v1alpha1`, `v1beta1`, `v1`), which moves on its own ladder with its own promise; see the [Glossary](/docs/reference/glossary/). In the 1.0 releases, the controller's resources are at `opmodel.dev/v1alpha1`.

## Where to start

- To try OPM, follow the [Quickstart](/docs/start/quickstart/).
- To install OPM, see [Install the CLI](/docs/start/install-the-cli/) and [Install the controller](/docs/start/install-the-controller/).
- To understand how it works, read [What OPM is](/docs/start/what-is-opm/).
- If you know Kubernetes or Helm, read [OPM for Kubernetes users](/docs/start/opm-for-kubernetes-users/).
- To know its limits, read [What OPM does not do](/docs/start/what-opm-does-not-do/).
- To see where the project is heading, read [Where OPM is going](/docs/start/vision/).
