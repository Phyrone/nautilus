# Nautilus Architecture

> **Status:** target architecture. Most of it is not implemented yet — see
> [Current state](#current-state) for what exists today. When code and this document
> disagree, this document describes where we are going; update it when a decision changes.

## Vision

Nautilus is a Kubernetes-native Minecraft network platform, loosely inspired by CloudNet.

**Kubernetes is the cloud master.** A network — proxies, dynamic server fleets and
persistent servers — is declared as custom resources, and Nautilus runs it. Unlike a plain
Helm chart around a server image, Nautilus understands the *lifecycle* of a Minecraft server:
proxies discover servers automatically, scale-down never kills a server with players on it,
servers are drained before they stop, and plugins get a cloud API to find players and
servers across the network.

Both kinds of networks are first-class:

- **Static networks** — a few long-lived, persistent servers behind a proxy.
- **Dynamic networks** — lobbies and many short-lived minigame servers that scale with demand.

**An integrated platform.** Kubernetes itself is modular; Nautilus is not meant to be assembled
by hand. One Helm chart installs a complete platform — registry, messaging, web UI, template
workspace, databases for plugins — and its parts are built to rely on each other. Nautilus is
also meant to be the base of a small ecosystem of plugins and tools built on its APIs.

## Principles

1. **Desired state lives in CRDs, and only there.** No external config database. Everything
   Nautilus creates can be rebuilt from the custom resources (GitOps-friendly).
2. **Every running server and proxy is a resource, and its status shows what it is doing.**
   State, player count and online players are in the status, so `kubectl`, the web UI and the
   operator all see the same thing. Player updates are batched, and high-frequency data (TPS,
   memory) stays out of etcd. See [Where data lives](#where-data-lives).
3. **Pods report their own status.** The sidecar in each pod writes the status of the resource
   the pod belongs to. The operator decides what should run; it is not a relay for what is
   running. Registration on the proxies and status keep working while the operator is down.
4. **The operator manages pods directly.** Deployments cannot know which pods are busy;
   lifecycle-aware scaling is the core of Nautilus.
5. **The server JVM holds no platform credentials.** Third-party plugins run in it and can read
   whatever it can. The Kubernetes token and the NATS credentials are mounted only into the
   sidecar; the Java agent talks to nothing but the sidecar, over localhost. What the server
   itself needs — the forwarding secret, its bound databases — is unavoidably visible to it.
6. **Pods never download at startup.** Server software, plugins, the agent and templates are
   baked into an image by the builder. Pods only pull images; the kubelet caches them.
7. **Rust by default, Kotlin where the JVM ecosystem is needed** — the Java agent and
   platform plugins (they run inside the server) and the builder (Jib, JGit). The web UI is
   TypeScript (SvelteKit).
8. **Integrated, not assembled.** Operator, builder, registry, NATS, workspace and web UI are
   one platform: they are installed together and may rely on each other. Only the database
   engines for plugins are optional. Third-party parts can be replaced by an existing
   installation (e.g. a CloudNativePG the cluster already runs).
9. **Integrated does not mean fragile.** Starting servers from existing images and letting
   players join must keep working when the web UI, the workspace, PostgreSQL or NATS is down.
   Losing one of them costs its own features, not the network.

## Scope

**v1 platforms:** Velocity (proxy), Paper and its forks — Paper, Purpur, Folia (server).
Plugins can be installed from Modrinth, Hangar and Spiget (Paper runs Spigot plugins).

**Out of scope for v1** (may come later): BungeeCord, Waterfall, Spigot/CraftBukkit as a
platform, Fabric/Forge/modded servers, Agones, world backups, multi-Kubernetes-cluster
networks.

## CloudNet → Nautilus

| CloudNet                        | Nautilus                                                        |
|---------------------------------|-----------------------------------------------------------------|
| Node / cluster of nodes         | Kubernetes + `operator`                                         |
| Task (dynamic services)         | `MinecraftServerFleet`, `MinecraftProxyFleet`                   |
| Static service                  | `MinecraftServer` created by an admin (persistent)              |
| Template (local, S3, …)         | `MinecraftTemplate` (git, OCI, ConfigMap)                       |
| Local template storage, editing | `workspace`: built-in git repos, web UI + SFTP, save = commit   |
| Copy a service to its template  | `MinecraftEditSession`                                          |
| Group configuration             | Cluster defaults + ordered template layers                      |
| Service (`Lobby-1`)             | `MinecraftServer` / `MinecraftProxy` (`lobby-1`) and its Pod    |
| Bridge module / Driver API      | Java agent API (player & service API) + NATS (channel messages) |
| REST module / web interface     | `webui` (SvelteKit)                                             |
| SyncProxy (MOTD, maintenance)   | Velocity plugin features (later)                                |

## Components

```
 kubectl / GitOps ──┐
 web UI ────────────┤ custom resources
                    ▼
 ┌─────────────────────── Kubernetes API ────────────────────────┐
 │ spec: what should run          status: what is running        │
 └──▲──────────────▲───────────────────────────────▲─────────────┘
    │ reconcile    │ claim MinecraftBuild          │ own status, hints,
    │              │                               │ server list
 ┌──┴───────┐   ┌──┴───────┐ push  ┌──────────┐    │
 │ operator │   │ builder  │──────▶│ registry │    │
 └──────────┘   └──────────┘       └────┬─────┘    │
                                        │ pull     │
              ┌─────────────────────────▼──────────┴───────────┐
              │ server / proxy pod                             │
              │  init:    provisioner (exits)                  │
              │  sidecar: nautilus sidecar ◀─ localhost ─┐     │
              │  main:    java @argfile                  │     │
              │             Java agent ──────────────────┘     │
              │             + Paper / Velocity plugin          │
              └────────────────────┬───────────────────────────┘
                                   │ sidecar only
                            NATS / JetStream

 players ──▶ proxy pod (Velocity) ──▶ server pod (Paper)
```

| Component     | Language     | Location               | Responsibility                                                                                          |
|---------------|--------------|------------------------|---------------------------------------------------------------------------------------------------------|
| `crds`        | Rust         | `lib/crds`             | API types — single source of truth. Generates the CRD YAML, from which Kotlin types are generated for the builder. |
| `operator`    | Rust         | `services/operator`    | Reconciles CRDs: turns fleets into servers and proxies, those into pods, creates `MinecraftBuild`s, scales, assigns allocations. Leader-elected. |
| `builder`     | Kotlin       | `services/builder`     | Watches `MinecraftBuild`s: resolves and fetches sources, builds images with Jib, pushes them, checks for updates. |
| `sidecar`     | Rust         | `services/sidecar`\*   | Runs next to every server/proxy JVM. The pod's only connection to Kubernetes and NATS: writes the resource's status, passes hints to the agent, serves the pod's management API. See [Sidecar](#sidecar). |
| `provisioner` | Rust         | `services/provisioner` | Init container in every server/proxy pod: prepares the data volume and the launch arguments, then exits. |
| `agent`       | Kotlin       | `services/agent`       | Generic Java agent attached to every server/proxy JVM. Starts the server, owns the lifecycle, collects JVM metrics, serves health and metrics, provides the Java/Kotlin API, and reaches the platform through the sidecar. See [Java agent](#java-agent). |
| platform plugins | Kotlin    | `services/agent/{paper,velocity}` | Thin adapters: register the platform's features, services and metrics with the agent API and report readiness. The Paper plugin must be Folia-safe. |
| `workspace`   | Rust         | `services/workspace`\* | Hosts the built-in template repositories (git, LFS), drafts, SFTP, and saves edit sessions; also runs as an extra container in edit-session pods. See [Workspace](#workspace). |
| `webui`       | TypeScript (SvelteKit) | `services/webui`\* | Web interface for admins. Calls the Kubernetes API (custom resources) and the Nautilus APIs directly. See [Web UI](#web-ui). |
| protocol      | Protobuf, ConnectRPC | `proto/`       | All RPC contracts (agent ↔ sidecar, the pod management API). ConnectRPC is gRPC-compatible. JVM code is generated with buf, Rust code in `build.rs`. |

\* Not created yet. The sidecar and the provisioner can be one binary with two modes, since both
run in the same pods and ship in the same base image.

One installation serves every network in the Kubernetes cluster; state is partitioned by
`MinecraftCluster`.

### Installation

One Helm chart installs everything as one platform. Third-party parts can be replaced by an
existing installation — two copies of the same operator in one cluster would fight over the
same CRDs.

| Part              | Role                                                         | Can be replaced or left out                |
|-------------------|--------------------------------------------------------------|--------------------------------------------|
| operator, builder | Control plane                                                | No                                         |
| `workspace`       | Built-in template repositories, SFTP, edit sessions          | No (external git repos and OCI images work next to it) |
| `webui`           | Web interface                                                | No (`kubectl` and GitOps work next to it)  |
| OCI registry (zot) | Server images built by the builder                          | Replaceable by an existing registry        |
| NATS + JetStream  | Messages between servers, shared live data                   | Replaceable by an existing NATS            |
| CloudNativePG     | PostgreSQL: web UI accounts, PostgreSQL data services        | Replaceable by an existing CloudNativePG; the web UI also accepts an external PostgreSQL |
| mariadb-operator  | MariaDB data services                                        | Replaceable, or left out: no MariaDB data services |
| Valkey backend    | Valkey data services                                         | Can be left out: no Valkey data services   |

When a resource needs a database engine that is not installed, the operator reports a clear
status condition instead of failing silently.

What an outage costs:

| Down                  | Still works                                                | Stops                                        |
|-----------------------|------------------------------------------------------------|----------------------------------------------|
| operator              | Running servers, joining, status, proxy registration       | Scaling, replacing pods, rollouts, allocation |
| Kubernetes API        | Running servers; proxies keep their last known server list | Any change                                   |
| builder               | Everything running, new pods from existing images          | New builds                                   |
| registry              | Everything running, new pods on nodes that cached the image | New pods on other nodes, new builds         |
| NATS                  | Servers, joining, scaling                                  | Channel messages, network-wide player lookup |
| workspace             | Everything running, existing images                        | Editing templates, builds from built-in templates |
| web UI, PostgreSQL    | Everything except the web UI and plugins using that PostgreSQL | The web UI, those plugins                |

## Resource model

API group `nautilus.phyrone.de`, version `v1alpha1`. All resources are namespaced.

| Kind                   | Purpose                                                                                                        |
|------------------------|----------------------------------------------------------------------------------------------------------------|
| `MinecraftCluster`     | A network. Owns the Velocity forwarding secret, network-wide defaults (JVM flags, templates) and its NetworkPolicy. |
| `MinecraftProxyFleet`  | A set of interchangeable proxies, exposed via a `LoadBalancer`/`NodePort` Service. Creates `MinecraftProxy`s.  |
| `MinecraftProxy`       | One running Velocity proxy and its status. Created by a proxy fleet.                                           |
| `MinecraftServerFleet` | Interchangeable, ephemeral servers (lobbies, minigames). Min/max replicas and a scaling policy. Creates `MinecraftServer`s. |
| `MinecraftServer`      | One server and its status. Created by a fleet (ephemeral) or by an admin (persistent, e.g. survival, with a PVC). |
| `MinecraftServerAllocation` | A request for a server from a fleet, e.g. for a match. Answered by the operator. See [Allocation](#allocation). |
| `MinecraftTemplate`    | A reusable layer of files: git or OCI (baked in at build time), or ConfigMap (applied at runtime).             |
| `MinecraftBuild`       | One image build: the inputs, the resolved lock and the resulting image digest. Created by the operator.        |
| `MinecraftEditSession` | A server outside any fleet for editing one template in-game; saving commits its changes. See [Edit sessions](#edit-sessions). |
| `MinecraftDataService` | A database for plugins (PostgreSQL, MariaDB, Valkey), bound to networks, fleets or servers. See [Data services](#data-services). |

Every fleet, server and proxy references its network via `spec.cluster`. Every resource reports
`status.conditions` and `status.observedGeneration`, and emits Events.

### Scoping and sharing

A namespace may contain **many networks**. Some resources are shared by all networks in a
namespace, others belong to one network:

| Shared per namespace                                        | Per network (`MinecraftCluster`)                       |
|-------------------------------------------------------------|--------------------------------------------------------|
| `MinecraftTemplate`s (any network may use them)             | Velocity forwarding secret                             |
| `MinecraftBuild`s (identical inputs → one build, one image) | NetworkPolicy (only its proxies may reach its servers) |
| `MinecraftDataService`s (bound where needed)                | NATS account (a network cannot read another's messages)  |

The builder's download and layer cache is installation-wide: it is content-addressed and
holds public artifacts, so sharing it across namespaces is safe. Private inputs (template
repositories, credentials) are only read from the build's own namespace.

Objects created per network are prefixed with the cluster name and carry the
`nautilus.phyrone.de/cluster` label.

Networks in one namespace are separated from each other's traffic, not from each other's
metadata: Kubernetes RBAC cannot restrict reads by label, so a sidecar could list the servers of
every network in its namespace. Networks that must not see each other belong in separate
namespaces.

### Owned objects

Fleets never create pods themselves; every pod belongs to exactly one server or proxy resource:

```
MinecraftServerFleet ──▶ MinecraftServer ──▶ Pod (+ PVC if persistent)
MinecraftProxyFleet  ──▶ MinecraftProxy  ──▶ Pod
```

- **Fleets** create `MinecraftServer`s with CloudNet-style ordinal names (`lobby-1`, `lobby-2`,
  …), reusing the lowest free number. Fleet servers are ephemeral: once stopped, the resource
  and its pod are deleted, and the fleet creates a new one if it needs it.
- **`MinecraftServer`** owns one Pod of the same name. A server created by an admin is
  persistent: it also has a PVC, and its pod is created again after it stops. The PVC is
  *retained* when the server is deleted unless the spec asks otherwise — deleting a resource
  must never silently delete a world.
- **Proxy fleets** create `MinecraftProxy`s and own the public Service.
- **Edit sessions** create a `MinecraftServer` of their own, which belongs to no fleet.
- **Builds:** the operator creates a `MinecraftBuild` per distinct set of inputs and
  references its image digest from the pods it creates.
- All writes use server-side apply. The operator and the sidecar have a field manager each and
  own separate fields (see [Status](#status)).

### Status

The status of a `MinecraftServer` or `MinecraftProxy` has two writers with separate fields:

| Field                           | Written by | Content                                                       |
|---------------------------------|------------|---------------------------------------------------------------|
| `state`                         | sidecar    | Lifecycle state, reported by the agent. The operator sets it only while no sidecar runs |
| `players.count`, `players.max`  | sidecar    | Player count and slots                                        |
| `players.online`                | sidecar    | Name and UUID of each online player (servers only)            |
| `conditions`, `observedGeneration`, `address` | operator | Including `Ready`, taken from the pod's readiness |

- **State changes are written at once; player changes are batched** to at most one write every
  few seconds per server. Player data in the status is therefore slightly old: good for
  display and scaling, never the basis for a decision that must not be wrong.
- **The player list is capped** so the object stays small; `players.count` is always exact.
- **Proxies report only the count.** Every player on a proxy is also on a server, and a proxy's
  list would be rewritten on every join and leave. Which proxy and server a player is on is
  kept in NATS.
- Fleets sum up the counts of their members in their own status.
- Player names and UUIDs are personal data: whoever may read `MinecraftServer`s can see who is
  online. They disappear with the resource and are not kept as history.

## Server lifecycle

```
Pending → Starting → Ready ⇄ InUse → Draining → Stopped
```

| State      | Meaning                                                                  |
|------------|--------------------------------------------------------------------------|
| `Pending`  | Resource created; the pod is not scheduled or the provisioner is running. |
| `Starting` | Server process is booting.                                               |
| `Ready`    | Accepts players; registered on the proxies.                              |
| `InUse`    | Has players or is allocated (e.g. a running match).                      |
| `Draining` | No new players; existing ones are moved away or the round finishes.      |
| `Stopped`  | Process exited. Fleet servers are deleted, persistent ones start again.  |

The Java agent owns the state from `Starting` on: it reports `Starting` as soon as the JVM runs,
and `Ready` once the platform plugin (and any plugin that registered a readiness check) reports
ready. The sidecar writes it to the resource's `status.state`. The operator sets it only
while there is no sidecar to do so: `Pending` when it creates the resource, and `Stopped` if the
pod ended without reporting it.

**Health:** crashes and hangs are handled by Kubernetes health checks, not by a lifecycle state.
A failed readiness probe takes the server off the proxies; a failed liveness probe or a crash
ends the pod, and the operator replaces it. Pods use `restartPolicy: Never`, so a
replacement always starts with a new pod instead of a half-used `/data`. The liveness probe must
tolerate long pauses (world generation, garbage collection).

**Scaling rule:** scale-down picks `Ready` servers without players first. A fleet's scaling policy
can keep a buffer of empty `Ready` servers.

### Draining

The operator does not stop servers, it asks them to. It sets a drain hint in the spec
(`spec.drain`: a reason and an optional deadline), the sidecar passes it to the agent, and the
agent decides when and how to follow it:

1. The agent moves to `Draining`: it stops accepting players and lets the round finish or moves
   the players away. With the reason `ScaleDown` it may do nothing as long as players are on it.
2. Once empty, the agent shuts the server down (saving through its own shutdown hook) and the
   state becomes `Stopped`.
3. The operator deletes the pod only once the server is `Stopped` or the deadline has passed.
   Without a deadline it waits.

So the status being a few seconds old is harmless: if a player joins just as the operator picks
the server, the agent knows and the server keeps running. The operator can also withdraw a hint
that has not been followed yet.

**Shutdowns the operator did not start** (node drain, eviction, `kubectl delete pod`): a `preStop`
hook tells the agent to drain, and the pod's grace period, set per fleet or server, gives it time.
PodDisruptionBudgets keep evictions away from servers that are `InUse`. When a node is cordoned,
the operator sends its servers a drain hint, so a node drain makes progress.

**Proxies** drain the same way, but their players cannot simply be moved: the connection ends
with the proxy. A draining proxy leaves the public Service at once, so it gets no new players, and
waits for its players to leave until the deadline.

### Allocation

A plugin that needs a server (e.g. for a match) asks the agent API; the sidecar creates a
`MinecraftServerAllocation` naming the fleet. The operator picks a `Ready` server without a drain
hint, marks it as allocated in its spec and writes its name to the allocation's status; the
server's agent then moves it to `InUse`. The
operator is the only one that assigns, and the write fails if the server changed in the meantime
(resourceVersion), so a server is never given out twice. If none is free, the allocation waits
and the fleet scales up within its limits.

## Images, templates and provisioning

Nautilus replaces the itzg images with its own stack. Everything a server needs is an
ordered stack of layers; the builder bakes the stable part into an image, the provisioner
adds the per-pod part at startup.

### Templates

A `MinecraftTemplate` is a layer of files (configs, worlds, datapacks, …). Servers, fleets
and cluster defaults reference templates in order; later layers win.

| Source      | Applied        | Use                                                                   |
|-------------|----------------|-----------------------------------------------------------------------|
| `git`       | at build time  | The default. A built-in repository (see [Workspace](#workspace)) or any external repo + ref + path. |
| `oci`       | at build time  | For advanced users: an image pushed by their own CI/CD pipeline.     |
| `configMap` | at runtime     | Small text configs. Changes apply without a rebuild.                  |

A `git` template without a URL uses the built-in repository of the same name, created on
demand. Pods never clone git or fetch templates themselves.

### Workspace

The built-in way to manage templates, modelled on CloudNet's local templates: admins edit
files as in a plain file system, and the only extra step is **saving**. The `workspace`
service hosts:

- **Git repositories**, one per built-in template, on its own volume. Advanced users can
  clone and push them directly (git over HTTP).
- **A draft per template** — a working tree, editable through the web UI and over **SFTP**.
  The web UI shows the unsaved changes; *Save* commits them (author = the signed-in user,
  optional message), *Discard* resets the draft. If the branch moved in the meantime (a direct
  push), the save is rebased, and fails with the conflicting paths if that is not possible.
- **An LFS server.** World files (`region/*.mca`, …) are stored through LFS automatically
  (the workspace manages `.gitattributes`), so the repository history does not grow with
  every world save; LFS stores each file content-addressed, so changing one region file
  stores one new region file.

After a save, the workspace tells the operator about the new commit (an annotation on the
`MinecraftTemplate`), the operator creates a new `MinecraftBuild`, and the change rolls out
like any other image change (see [Rollouts](#rollouts)).

Templates can also come from external git repositories or OCI images. The workspace is stateful (a single
replica with a volume) — the one place where template content lives outside CRDs and
external repositories, so its volume must be backed up, or each repository mirrored to an
external remote.

### Edit sessions

Some changes need the running game — building on a map, placing NPCs, configuring a plugin
in-game. A `MinecraftEditSession` starts a server for editing one template:

- It runs the same stack as a server or fleet it is based on (same build inputs), so the
  editor sees what players will see. The session records the template commit it started
  from.
- It is **not part of a fleet**: never scaled down, not in a fleet's pool. It is
  registered on its network's proxies under its own name, for the admins who edit it, and
  keeps its data on a PVC until the session is deleted.
- Its `/data` is also reachable over SFTP (a workspace container in the session's pod), so
  in-game and file edits go into the same save.
- **Save** commits the session's changes to the template, like a draft:
  1. the workspace asks the agent, through the pod's management API, to flush and pause world saving (`save-all flush`,
     `save-off`; the Paper plugin does this Folia-safe);
  2. the workspace container diffs `/data` against the provisioner's manifest: changed and new files go
     to the edited template, files of other layers, installed software and plugins are
     never committed, and server-generated files (logs, caches, `session.lock`, …) are
     excluded by a default ignore list plus the template's `.gitignore`;
  3. it commits on top of the session's base commit and pushes (rebasing as for drafts);
  4. the agent resumes world saving.

  The session keeps running and can be saved again. Saving produces a new template version
  and a new build, so fleets using the template pick up the edited map as they roll over.
  A persistent server only gets a template's world when its PVC is first filled — the
  provisioner never touches server-written data — so an edited map does not reach existing
  persistent worlds (see [Open questions](#open-questions)).
- Deleting a session deletes its PVC — it only holds a working copy. The web UI warns
  about unsaved changes first.

A session can edit a template from any `git` source the workspace can push to; `oci`
templates are read-only.

Server software, plugins, the Java agent and the platform plugins are **not** template
content. They are declared in
the spec (`install`) and resolved by the builder, so they can be pinned, deduplicated and
cached.

### Builder

For each `MinecraftBuild` the builder:

1. **Resolves** every input to an exact version: git ref → commit, OCI tag → digest,
   `latest` → a concrete Paper build and plugin versions. The result is the *lock*, stored in
   the build's status.
2. **Fetches** everything through its content-addressed cache, verifying hashes.
3. **Pre-patches paperclip** (`-Dpaperclip.patchonly=true`), so pods never download the
   Mojang server jar.
4. **Assembles the image with Jib**, least-changing layers first, so fleets share layers:
   JRE base + provisioner + sidecar → server software → plugins → Java agent + platform plugin →
   templates (one layer each) → build-time config.
5. **Pushes** it to the internal registry and reports the digest in the build's status.

Builds are reproducible: identical locks produce identical digests, so a build whose lock
already exists is skipped. The builder periodically re-resolves inputs according to each
input's update policy (pinned, patch updates, latest); a changed lock produces a new image.
Images no longer referenced by any build are garbage-collected.

The base images (JRE per required Java version, plus the provisioner and sidecar) are published
by the project.

### Rollouts

When a server's image or runtime ConfigMaps change (the operator puts their hash on the pod):

- **Fleets:** new servers use the new version; as they become `Ready`, old ones get a
  drain hint without a deadline and keep running until they are empty. No forced restarts.
- **Persistent servers:** the change applies on the next restart.

### Pod layout

```
init container  provisioner   image: <build>@<digest>   volume /data (emptyDir or PVC)
sidecar         sidecar       image: <build>@<digest>   Kubernetes token, NATS credentials
main container  java @argfile image: <build>@<digest>   volume /data
```

The sidecar is a native Kubernetes sidecar (an init container with `restartPolicy: Always`): it
starts before the server and stops after it, so it can still write the final state. The pod's
ServiceAccount token is not mounted automatically; it is projected into the sidecar only.

The **provisioner** runs from the same image as the server, so it can see the baked files.
It:

1. **Syncs** the baked server tree from the image into `/data`. For persistent servers and
   edit sessions it keeps a manifest of the files it manages, and which layer each comes from: managed files (jars, template configs) are
   updated or removed, the world and other server-written data are never touched.
2. **Applies runtime layers** (ConfigMaps).
3. **Patches configs** declaratively: set keys in `.properties`/YAML/TOML, replace
   placeholders with values from Secrets and the downward API (server name, addresses,
   forwarding secret).
4. **Runs scripts** from templates, as an escape hatch for everything else.
5. **Writes the JVM argfile**: memory from the pod's resources, flags, `-javaagent` for the
   Nautilus agent, and the server to start.
6. **Exits.** A failure fails the pod start visibly.

The **main container** runs `java @argfile` directly. The Java agent starts the server and
serves everything that needs the running server — health and readiness probes, metrics,
the API (see [In the pod](#in-the-pod)).

### Builder cache and concurrency

The builder's download and layer cache is shared by every build of the installation, and
must stay correct with **several builds running at once, in one builder process or across
several builder replicas**:

- **Entries are immutable and content-addressed.** A download goes to a temporary file, is
  verified against its hash and published with an atomic rename. Concurrent downloads of
  the same artifact are harmless (same content, same name), and an entry is never modified
  after it is published.
- **In-flight downloads are deduplicated** where possible (one fetch per hash at a time), but
  correctness never depends on it.
- **Garbage collection must not delete entries in use** by a running build (mark/lease
  entries, or collect only entries unused for longer than any build can take).
- **Each `MinecraftBuild` is worked on by one process at a time**, claimed through its status
  with optimistic concurrency (resourceVersion) or a Lease.
- With more than one builder replica, the cache volume must be `ReadWriteMany`, or each
  replica keeps its own cache.

### Registry

Nautilus ships its own registry, [zot](https://zotregistry.dev/), deployed by the Helm chart
by default. The builder pushes
to it and the kubelet on every node pulls from it. Admins can opt out and configure their
own registry instead (credentials for pushing, `imagePullSecrets` for pulling).

The kubelet pulls over the node's network, not the cluster's, so the bundled registry cannot
simply be addressed by its in-cluster Service name; the Helm chart must expose it to the
nodes (see [Open questions](#open-questions)).

## Communication

- **Protocol:** all RPC is ConnectRPC (gRPC-compatible), defined in `proto/`. Bidirectional
  streams need HTTP/2, which is available inside the cluster.
- **The Kubernetes API is where the parts meet.** The operator, the builder and the pods do not
  call each other; they read and write resources. Operator ↔ builder goes through
  `MinecraftBuild`, operator → server through the spec (drain hint, allocation), server →
  operator through the status.
- **Sidecar → Kubernetes:** writes its own resource's status and watches that resource for hints.
  Sidecars of proxies also watch their network's servers. Sidecars of servers do not — with
  every server watching every other, each change would be sent to every pod. They look servers up
  on request.
- **Proxy registration:** the Velocity plugin gets the network's servers from its sidecar and
  registers those that are `Ready` or `InUse` and whose `Ready` condition is true. There is no
  static server list in `velocity.toml`.
- **Agent ↔ sidecar:** ConnectRPC over localhost. Neither side is reachable this way from outside
  the pod.
- **Calls into a running server** (web UI: console, commands; workspace: pause saving; other
  sidecars: "send this player to server X") go to the pod's management API, served by the
  sidecar.
- **Messaging:** sidecars connect to NATS on behalf of their agents.
  - *NATS* (core) for fan-out and fire-and-forget — channel messages between plugins, events.
  - *NATS JetStream* when messages or data must survive — durable event streams, work queues,
    and key/value buckets for shared live data such as player locations. Proxies write the
    locations of their players and refresh them; entries expire, so a crashed proxy leaves no
    stale players behind.

  Each network has its own NATS account, so a network can never read another network's messages.
  Its credentials are in a Secret created by the operator and mounted into the sidecar only.

### Authentication

- **Sidecar → Kubernetes:** the pod's ServiceAccount token. RBAC allows reading servers and
  proxies, patching their `status` and creating allocations, all in the pod's own namespace.
- **Only its own resource:** RBAC alone would let a pod patch any server's status. A
  ValidatingAdmissionPolicy, installed with the chart, compares the pod name in the token with
  the name of the resource (they are the same) and rejects everything else, as well as changes to
  the fields the operator owns and allocations for another network.
- **Callers → management API:** callers present a short-lived ServiceAccount token issued for
  this purpose (its own audience). The sidecar verifies it offline against the cluster's public
  signing keys and checks who is calling: the web UI and the workspace, or a pod of the same
  network. No shared secrets.

## Where data lives

| Data                                                    | Stored in                                   |
|---------------------------------------------------------|---------------------------------------------|
| Desired state (networks, fleets, servers, templates)    | CRDs (etcd)                                 |
| Template content                                        | Git repositories (built-in or external), OCI images, ConfigMaps |
| Unsaved template edits                                  | Workspace drafts, edit-session PVCs         |
| Lifecycle state, player count, online players           | Status of the server or proxy (etcd), written by its sidecar |
| High-frequency data of one server (TPS, memory, …)      | That server's agent, as metrics or on request |
| Shared live data (player → proxy and server)            | NATS JetStream key/value, expiring          |
| Messages and events                                     | NATS / JetStream                            |
| Web UI accounts and sessions                            | PostgreSQL (CloudNativePG)                  |
| Durable data that is neither desired nor live state (history, audit, …) | PostgreSQL (CloudNativePG)                  |
| Plugin data (permissions, economy, stats, …)            | Data services (PostgreSQL, MariaDB, Valkey) |

## In the pod

### Sidecar

The sidecar is the pod's only connection to the platform, similar to the SDK server of Agones. It
exists because the JVM is not a safe place for credentials: every plugin can read what the server
can read. It:

- **writes the status** of the pod's server or proxy, batching player updates;
- **watches the resource** and passes drain hints and allocations to the agent;
- **provides the network's servers** to the Velocity plugin, and lookups to plugins;
- **connects to NATS** for channel messages, events and player locations;
- **serves the pod's management API** and authenticates its callers.

The agent can only do through the sidecar what its pod is allowed to do. A malicious plugin can
misreport its own server, but not touch another one.

The sidecar holds no state of its own. If it restarts, it reads the resource and asks the agent
for the current state; the server keeps running meanwhile.

### Java agent

Every server and proxy JVM runs the Nautilus **Java agent**, attached with `-javaagent` in
the argfile. It is generic — nothing in it is specific to Paper or Velocity. It:

- **starts the server** — it runs before the platform and then launches it, so it is up
  (and reporting `Starting`) before the platform has loaded;
- **owns the lifecycle state** and reports it to the sidecar, together with the players;
- **follows hints** (drain, allocation) and decides when the server stops;
- **collects generic metrics** (memory, GC, threads, CPU);
- **has JVM instrumentation access** (`java.lang.instrument`) for hooks where no platform
  API exists;
- **serves health and metrics**, and the API the sidecar calls;
- **provides the Java/Kotlin API** used by the platform plugins and third-party plugins.

**Class loading:** the agent jar is on the system class path, which every plugin class
loader can see. Only the public API package may be visible there. The implementation and
all its dependencies (Kotlin stdlib, coroutines, protobuf, ConnectRPC) are relocated or
loaded in an isolated class loader, so they never clash with the versions plugins bring.

### Platform plugins

The Paper and Velocity plugins are thin adapters. They use the agent API to register what
the platform provides — features, services, metrics (players, TPS/MSPT, …) — and report the
server ready. The Velocity plugin also registers the network's servers, which it gets from the
sidecar.
The Paper plugin must be Folia-safe (region/entity schedulers, no single main thread).

Supporting a new platform means writing a new adapter plugin, not a new agent.

### Endpoints

- **Health and readiness** (agent) — used by the Kubernetes probes. Readiness follows the
  lifecycle (`Ready`/`InUse` only). The agent serves them itself, so a restarting sidecar never
  makes a server look unhealthy.
- **Metrics** (agent) — Prometheus format: the agent's JVM metrics plus everything plugins
  registered.
- **Management API** (sidecar) — ConnectRPC, for interacting with the running server or proxy
  (e.g. players, console, commands). The sidecar authenticates the caller and forwards the call
  to the agent, whose own API listens on localhost only.

### Developer API

Plugins get a Java/Kotlin API from the agent, roughly equivalent to CloudNet's Driver/Bridge
API:

- register features, services, metrics and readiness checks
- list servers and fleets of the network, with state and player counts
- look up a player (which proxy, which server)
- send a player to a server or to a fleet ("any free lobby")
- request a server from a fleet ([allocation](#allocation), e.g. for a match)
- publish/subscribe channel messages across the network
- lifecycle events (server started, player joined network, …)

## Web UI

A SvelteKit app, deployed in the cluster as its own service and exposed to admins (e.g.
via Ingress). Its server side talks directly to:

- the **Kubernetes API**, for everything declarative and for state — creating and editing
  networks, fleets, servers and templates means writing the custom resources, exactly as
  `kubectl` or GitOps would; server state and online players come from the status;
- the **management API of a pod** (ConnectRPC), for interacting with a running server —
  console, commands;
- the **workspace**, for template drafts and edit sessions.

The web UI is part of the platform, but not a gatekeeper: resources can always be managed with
`kubectl` or GitOps as well.

**Accounts:** [better-auth](https://www.better-auth.com/), with drizzle on
[postgres.js](https://github.com/porsager/postgres), storing users and sessions in
PostgreSQL — by default a CloudNativePG cluster installed with it, or any external
PostgreSQL. The web UI has its own users and roles.

**Authorization:** the web UI calls Kubernetes with its own service account, whose RBAC is
limited to Nautilus resources. It must check the signed-in user's role before every call —
its service account is powerful, which makes the web UI a high-value target.

## Data services

Many plugins need a database — permissions (LuckPerms), economy, statistics — most of them
MySQL/MariaDB, some PostgreSQL or Redis-compatible. Nautilus provides these as **data
services** that admins create in the web UI (or as YAML) and bind to servers. Each engine can
be left out; a data service whose engine is not installed gets a status
condition saying so.

| Engine                      | Run by                           |
|-----------------------------|----------------------------------|
| PostgreSQL                  | CloudNativePG                    |
| MariaDB (MySQL-compatible)  | mariadb-operator                 |
| Valkey (Redis-compatible)   | open (see [Open questions](#open-questions)) |

Proposed model:

- **`MinecraftDataService`** — one database server: engine, version, replicas (HA),
  storage, backups. The operator translates it into the backend operator's resources.
  Shared per namespace; any network may bind to it.
- **Bindings** in a `MinecraftCluster`, fleet or server spec, e.g.
  `dataServices: [{ name: luckperms, service: main-mariadb }]`. For each binding the operator
  creates a dedicated database and user (Valkey: an ACL user restricted to a key prefix) and
  a credentials Secret. A binding on a cluster is shared by all its servers — LuckPerms needs
  one database for the whole network.
- **Into the servers:** the provisioner offers each binding's credentials as placeholders
  (e.g. `${data.luckperms.host}`, `.port`, `.database`, `.username`, `.password`,
  `.jdbcUrl`) for plugin configs from templates. Credentials never end up in templates or
  images.
- **Access:** NetworkPolicies let only bound pods reach a data service.
- **Retention:** removing a binding or deleting a data service never silently drops data;
  deletion of the data must be explicit.
- **Backups** are done by the backend operators (to object storage).

## Networking and security

- Only proxies (to players) and the web UI and workspace SFTP/git (to admins) are exposed outside
  the cluster.
  Servers and data services get internal Services only.
- A per-network NetworkPolicy lets only that network's proxies reach its servers' game port.
  The management API is reachable only by the web UI, the workspace and pods of the same network;
  health and metrics only by probes and scraping.
- Servers run in offline mode behind Velocity *modern forwarding*, using the network's secret.
  A server must never be reachable without forwarding.
- The operator holds the broad RBAC; the builder and the web UI are limited to what they need.
  Server and proxy pods may only write their own status, and the JVM has no token at all
  (see [Authentication](#authentication)).
- Server images live only in the internal registry; the project never publishes images that
  contain Minecraft server software.

## Milestones

1. **Foundations** — remove legacy modules, reshape the CRDs to this model, add leader
   election, status conditions, RBAC and a Helm chart with operator, builder and registry.
   The other parts join the chart with their milestones.
2. **Images** — base images, Rust provisioner, builder with `MinecraftBuild` (Paper,
   Velocity, Modrinth/Hangar plugins, git templates).
3. **Static network** — `MinecraftCluster` (forwarding secret, NetworkPolicy),
   `MinecraftProxyFleet` and `MinecraftProxy`, persistent `MinecraftServer`, sidecar with status
   and admission policy, Java agent, Paper and Velocity plugins with dynamic proxy registration.
   *A player can join a server through the proxy.*
4. **Dynamic fleets** — `MinecraftServerFleet` creating `MinecraftServer`s, lifecycle-aware
   scaling, drain hints and rollouts; ConfigMap runtime layers; OCI templates.
5. **Developer API** — NATS, player lookup, send player, `MinecraftServerAllocation`, channel
   messaging, events.
6. **Web UI** — accounts (better-auth), manage networks, fleets, servers and templates; live
   state, consoles.
7. **Workspace** — built-in template repositories with LFS, drafts in the web UI and over
   SFTP, save = commit, `MinecraftEditSession`.
8. **Data services** — `MinecraftDataService` for PostgreSQL, MariaDB and Valkey, bindings,
   credentials placeholders, creation from the web UI.
9. **Later** — world backups, MOTD/maintenance on the proxy, more platforms, CLI, extension
   points for the ecosystem (designed once the base works).

## Current state

Where the code stands relative to the target (last reviewed 2026-09-29):

| Area                            | State                                                                                                      |
|---------------------------------|------------------------------------------------------------------------------------------------------------|
| `lib/crds`                      | Old model: `MinecraftCluster`, `MinecraftServer` (replicas + persistence toggle), `MinecraftProxy`, empty `MinecraftTemplate`. Rust → YAML → Java generation works. |
| `operator` — servers            | Runs itzg images via Deployment + headless Service. Persistence (StatefulSet) is broken: no PVC claim. No status. |
| `operator` — cluster            | Tracks member servers in status, runs a Squid download cache per namespace (to be removed: it cannot cache HTTPS). |
| `operator` — proxies            | Not implemented.                                                                                           |
| `operator` — stopped collector  | Deletes stopped pods of ephemeral servers; replaced by the lifecycle once fleets exist.                     |
| `provisioner`                   | Kotlin/JGit init container that clones git templates. To be rewritten in Rust with the new role.           |
| `builder`                       | Stub (Kotlin, Jib and JGit dependencies present).                                                          |
| `agent`                         | Empty plugin shells (Paper, Velocity, BungeeCord). No Java agent yet.                                      |
| web UI                          | Not started.                                                                                               |
| sidecar, protocol               | Not started. `proto/` holds a gRPC placeholder (grpc-java/grpc-kotlin); to move to ConnectRPC with buf.    |
| Legacy, to be removed           | `agent:bungee`, `lib:k8s`, `lib:app-commons`, `lib:api-client`.                                            |

## Open questions

- **Registry exposure:** how the bundled zot registry is reachable from the nodes (e.g.
  hostPort plus a containerd mirror config, or NodePort/Ingress with TLS).
- **NATS accounts:** how the operator creates an account per network in a running NATS (JWT
  accounts with a resolver, or generated server configuration), also for an existing NATS.
- **Player updates and etcd:** the batching interval and the cap of the player list need numbers
  from a load test (writes per second, and watch traffic to proxies and the web UI).
- **Builder isolation:** pre-patching paperclip runs a downloaded jar inside the builder, next to
  its registry credentials. Should it run in a separate Job without credentials?
- **Web UI → Kubernetes authorization:** should the web UI impersonate a Kubernetes group
  per role (e.g. `nautilus:admin`, `nautilus:viewer`), so Kubernetes RBAC stays the final
  check even if the web UI has a bug?
- **Valkey backend:** a Valkey operator (if a mature one exists) or Nautilus running Valkey
  itself (StatefulSet, optionally with replication)?
- **Data service model:** CRD naming and shape; one shared `MinecraftDataService` with many
  databases (proposed) vs. one server per binding.
- Worlds: plain template content, or their own concept with reset/persist policies? Today an
  edited template world never reaches an existing persistent server — should a persistent
  server be able to take a new template world (replace, keeping a backup), or be edited in
  place (e.g. maintenance mode plus SFTP on the server itself)?
- **Workspace authentication:** SFTP and git logins use web UI accounts (keys and tokens
  managed there) — is there a fallback while the web UI is down (e.g. keys from a Secret)?
- **Drafts:** one shared draft per template (proposed, like CloudNet), or one per user?
- **LFS retention:** when are LFS objects no longer referenced by kept history deleted?
- **Edit session access:** how the proxies restrict an edit session to its editors (a
  permission checked by the Velocity plugin?).
