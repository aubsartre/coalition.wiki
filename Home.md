### About
This repository fork is made for contributing source code to [Mercenaries Engineering](http://guerillarender.com/)'s [Coalition](https://github.com/MercenariesEngineering/coalition) render farm task manager from work done at [On Animation Studios](https://www.onanimationstudios.com).

This wiki page is for tracking the overall state of this forked repository.  It shows which branches are being worked on, which are in a stable (durable) state, and which are "unstable", ie temporary, subject to deletion, or subject to rebasing.

### Pull Requests to Upstream Coalition
* [PR #63:](https://github.com/MercenariesEngineering/coalition/pull/63) (Housekeeping, refactor) Normalize whitespace for all *.py files

### Stable Branches
Stable branches are not subject to rebasing.  If commits need to be altered, subsequent branches will be denoted by *_mk2, *_mk3, etc.
1. [**housekeeping_whitespace**](https://github.com/aubsartre/coalition/tree/housekeeping_whitespace) {submitted for review on [PR #63](https://github.com/MercenariesEngineering/coalition/pull/63)}

### Unstable Branches
These branches are subject to rebase or deletion, and so should not be relied upon.
1. [**housekeeping_misc**](https://github.com/aubsartre/coalition/commits/housekeeping_misc) {WIP; will be rebased}
1. [**postgres_extension**](https://github.com/aubsartre/coalition/tree/postgres_extension) {deprecated; will be deleted}
1. [**postgres_extension_mk2**](https://github.com/aubsartre/coalition/tree/postgres_extension_mk2) {WIP}

### Potential Future Contributions
* Patch the DB plugin system to handle other SQL DBs
* Add a Postgres extension
* Clean up the server startup sequence
* Extend the Docker containerization
* Add a plugin-callback system for important server- and client-side events
