# Nikaia Verified Registry

The package index of the [Nikaia](https://github.com/Nikaia-Foundation/Nikaia) language.

**Under construction.** The registry is not open yet: there are no packages in
it, and pull requests that add one cannot be checked or merged so far.

## What this repository will hold

* **One index file per package**: its owners and its published versions, each
  with the commit it is built from, its content hash and its dependencies. The
  sources stay in the package's own repository.
* **New versions by pull request.** Each one is built from the named commit and
  checked before it is merged, and the merge is signed by the registry.
* **The website** `packages.nikaia-lang.org`, written from this index: a page
  per package and a search. It is not online yet.

## Where the work happens

The tools are built in the
[Nikaia repository](https://github.com/Nikaia-Foundation/Nikaia). The design is
in [ADR-registry-1](https://github.com/Nikaia-Foundation/Nikaia/blob/main/docs/specification/adr/adr-registry-1.md),
and the steps to opening are tracked in
[issue 5431](https://github.com/Nikaia-Foundation/Nikaia/issues/5431).
