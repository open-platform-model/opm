---
title: "What OPM is"
description: "What OPM is, in Kubernetes terms, and the problem it solves."
type: explanation
weight: 5
---

Open Platform Model (OPM) is first and foremost an [application model](/docs/concepts/application-and-platform-models/). A module describes an application: its parts, and the settings you can change. To deploy it, you create a module instance, which holds your values. OPM renders the instance into plain Kubernetes objects.

This page assumes you run Kubernetes and have never used OPM or CUE, the language OPM files are written in. It explains the one idea of CUE you need, the four steps from a module to a cluster, and why OPM splits them. It uses the app from [Start here](/docs/start/), `web_app`, deployed as `shop`. To try OPM first, follow the [Quickstart](/docs/start/quickstart/).

## How it works

### A rule and a value are put together

CUE is a language for data that checks what you write. A rule is written in the same place and in the same way as a value. This is the rule for the number of replicas in `web_app`:

```cue
#config: {
	// ...
	replicas: int & >=1 | *1
	// ...
}
```

`&` means "and", `|` means "or", and `*` marks the default. The picture reads the line piece by piece, and tries three values:

{{< opm/rule-and-value >}}

No value overrides another: two different values for one setting are an error, whichever file came last. OPM is built on CUE for this reason. An app is put together from pieces that different people wrote, and CUE refuses the result when two of them disagree.

### A module describes the application

`#config` holds the settings and their rules. The rest of a module is its components, the parts of the application. `web_app` has one component, `web`, shortened here:

```cue
#components: {
	web: {
		bp.#StatelessWorkload
		tr.#Expose
		// ...

		spec: {
			statelessWorkload: {
				container: {
					// ...
					image: #config.image
					// ...
				}
				scaling: count: #config.replicas
				// ...
			}
			expose: {
				// ...
				type: #config.serviceType
			}
		}
	}
}
```

`bp.#StatelessWorkload` and `tr.#Expose` are building blocks from a catalog. `bp` and `tr` are the short names under which the file imports the catalog's blueprints and traits, and `#` marks a definition. The first block says that `web` is a workload that keeps no state, the second that its port is reachable. The component names no Deployment and no Service.

A module is published to an OCI registry under a path and a version, such as `opmodel.dev/modules/web_app@v1` and `1.2.0`. A published version never changes. See [Modules and instances](/docs/concepts/modules-and-instances/), [Components and blueprints](/docs/concepts/components-and-blueprints/) and [Resources and traits](/docs/concepts/resources-and-traits/).

### An instance holds your values

An instance names a module, and gives it values, a name and a namespace. These are the lines that matter in the instance `shop`:

```cue
// ...
metadata: {
	name:      "shop"
	namespace: "default"
}

#module: opmModule

values: {
	// ...
	replicas: 3
	// ...
}
```

`opm instance init` writes the files for you. `values.cue` holds the values, with `replicas: 1`, which you change to 3. `cue.mod/module.cue` holds the version of the module. The module itself is not copied, and one module can have many instances.

### The platform decides the objects

A catalog publishes the building blocks, and with them the transformers: rules that turn a component into Kubernetes objects. A platform is the set of catalogs a cluster uses, each at a fixed version. OPM publishes one catalog, `opmodel.dev/catalogs/opm`. New modules use its major 5, and a platform can hold major 4 beside it, for modules that have not moved yet.

At render, OPM compares `web` with every transformer of the platform. The one for stateless workloads makes a Deployment, the one for exposed ports makes a Service, and both are named `shop-web`. If nothing on the platform can handle the container, the render fails and says so. A trait such as `expose` is different: the catalog marks it optional, so without a transformer for it the render goes on with a warning, and there is no Service. See [How matching works](/docs/concepts/how-matching-works/) and [Platforms and catalogs](/docs/concepts/platforms-and-catalogs/).

### The CLI or the controller applies them

Rendering changes nothing in the cluster, and `opm instance build` shows you the objects. `opm instance apply` applies the objects from your machine. The OPM controller does the same from inside the cluster, for an instance you write as a `ModuleInstance` resource. The CLI needs no controller, and records what it applied in a `ModuleInstance` too. Both delete what a later render no longer produces, the controller only when you allow it, and both keep volume claims by default. Neither deletes a Namespace or a CRD. An instance belongs to one of the two, never to both. See [Modules and instances](/docs/concepts/modules-and-instances/#three-ways-an-instance-reaches-a-cluster) and [Deletion and pruning](/docs/operating/deletion-and-pruning/).

## In Kubernetes terms

You know this split from storage. A PersistentVolumeClaim asks for ten gigabytes, and names no disk. The cluster's StorageClass decides which storage system delivers them. OPM does the same for the whole application, and `backup` shows it best. OPM has no published backup provider yet, so that half of the picture is an example.

{{< opm/one-trait-any-provider >}}

The comparison stops at choice. A claim can name one of several StorageClasses, while a platform has at most one provider for a trait such as `backup`.

If you use Helm, a module takes the place of a chart and an instance the place of a release. A chart holds templates and writes the Kubernetes objects itself. A module has no templates, and the platform writes the objects. [OPM for Kubernetes users](/docs/start/opm-for-kubernetes-users/) compares term by term.

## Why it is built this way

### Authors and platform teams change different things

The author of an app knows what it needs. The team that runs the cluster knows how such a need is met there. When the platform changes how a stateless workload becomes objects, no module has to change. The same module can therefore become different objects on two platforms. See [The application model and the platform model](/docs/concepts/application-and-platform-models/).

### Mistakes show up before the cluster sees them

Settings are data with rules, not text that is pasted into a template. A wrong type or a number out of range stops the render. The versions of the module and its catalogs are written in files you can commit, so a new release of either changes nothing until you edit them.

## What enforces this

Each rule names what refuses a violation. `cue` is the CUE language itself, `kernel` is the part of OPM that renders, in the CLI and in the controller, and `publish` is the command that publishes a module or a catalog.

- `cue`: A value fits the rule its setting has in `#config`.
- `kernel`: Every component matches at least one transformer, and every resource and trait in it is handled by one. A trait that is marked optional, as most in the opm catalog are, only warns.
- `publish`: A published version is never published again.
