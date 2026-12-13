# 21. Extensions declare their host as a peer dependency

**A package that extends a host lists the host in `peerDependencies`, never in `dependencies`, so a project holds exactly one copy of the host and a version conflict fails loudly instead of installing a silent duplicate.**

A host is a package that other packages plug into: an entry-point implementation, a runtime, a framework. An extension is a package that adds to a host, such as a plant, a capability set or a plugin. The project installs the host; extensions attach to the copy the project already has.

## Problem

When an extension lists its host as a regular dependency, the package manager is free to install a second copy of the host inside the extension whenever the versions differ. Nothing fails. The project now has two hosts: its own at the top level and a private one nested under the extension. Which one runs depends on the path a tool happens to resolve, so a fix in the host the project upgraded may never execute, and the host's checks report on a copy that is not the one in use.

## Rule

1. **Peer, never regular.** Any package that extends a host lists the host in `peerDependencies`. It never lists the host in `dependencies`. A development copy for the extension's own tests belongs in `devDependencies`.
2. **One host per project, at the top level.** The project's own manifest names the host. Every extension attaches to that copy; none brings its own.
3. **Install fails loudly, never nests.** With npm 7 or later, a missing host is installed automatically from the peer declaration, and an incompatible one stops the install with a resolution error (`ERESOLVE`) instead of nesting a duplicate. A forced install that silences that error is not a fix.
4. **The host's doctor checks it.** The host's health check fails when it finds more than one copy of the host in the project, or when an installed extension's peer range is not satisfied by the copy that is present.
5. **Adding an extension is one command.** Adding an extension to an existing project is a single install command that brings the host and the extension to compatible versions together; the person never reconciles versions by hand.
6. **Choose the peer range deliberately and record why.** A peer range is a compatibility promise: an exact pin forces every project to move in lockstep, while a range that is too wide promises compatibility nobody tested. Pick the range the extension's tests cover, and record the reason beside it, for example in the changelog.
7. **Enforce it from the graph.** A check derived from the dependency graph fails when a host appears as a regular dependency of any extension. The list of hosts and extensions comes from the packages' own manifests, not from a hand-kept list.

This keeps the dependency direction of the [layers](../concepts/layer.md) visible in the manifests: the extension depends on the host's contract, and the project decides which host it runs.

## Without it

A project silently runs two copies of its host. An upgrade appears to succeed while the old code keeps running; the host's own checks inspect the wrong copy; and the failure surfaces much later, as behaviour that contradicts the installed version.

## Check

- **Pass:** No extension lists its host in `dependencies`; the project has exactly one copy of the host at the top level; the host's doctor reports a single copy and satisfied peer ranges; the graph-derived check runs in CI.
- **Fail:** An extension lists its host in `dependencies`, a second copy of the host is nested under an extension, or an install is forced past a resolution error.
- **Not applicable:** A package that only uses another package as a library, without extending it or plugging into it, declares it as an ordinary dependency.

## Example

A project installs host 0.1.5. It then adds an extension whose manifest lists the host in `dependencies` pinned to 0.1.6.

- **Not:** The install succeeds. The package manager nests host 0.1.6 under the extension, and the project keeps host 0.1.5 at the top level. The project's command line still resolves to the top-level copy, so the old 0.1.5 binary runs, while the extension was built and tested against 0.1.6. The host's doctor, run from the top-level copy, reports that all is well.
- **Instead:** The extension lists the host in `peerDependencies` with the range it was tested against, for example `^0.1.6`, and records why. Adding it to the project is one command that also moves the host to 0.1.6. If that is not possible, the install stops with `ERESOLVE` and names both versions, and the host's doctor fails on an unsatisfied peer range until the project resolves it.

## Limits

This rule governs packaging, not behaviour: it does not decide what an extension may change in its host. A peer declaration does not by itself prove compatibility; the extension's tests against the declared range do.

See the [layer](../concepts/layer.md) concept.
