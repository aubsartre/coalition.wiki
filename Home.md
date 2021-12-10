### About
This repository fork is made for contributing source code to [Mercenaries Engineering](http://guerillarender.com/)'s [Coalition](https://github.com/MercenariesEngineering/coalition) render farm task manager from work done at [On Animation Studios](https://www.onanimationstudios.com).

This wiki page is for tracking the overall state of this repository.

### Stable Branches
1. [**housekeeping_whitespace**](https://github.com/aubsartre/coalition/tree/housekeeping_whitespace) {submitted for review on [PR #63](https://github.com/MercenariesEngineering/coalition/pull/63)}
* Housekeeping branch with a single commit, [2918b54](https://github.com/aubsartre/coalition/commit/2918b540069cf839f0ec20a6dcf63383e1ed37d8) which normalizes all whitespace in Python files
* A pure refactor, it is expected to have no impact to code execution and no side effects
* The intention for this branch is for it to improve slightly on quality of life issues for coding with Coalition
* Accurate git blames: `git blame -w`
* Verification of whitespace only changes: `git diff --ignore-space-change --ignore-blank-lines master 2918b54`

### Pull Requests to Upstream Coalition
* [PR #63](https://github.com/MercenariesEngineering/coalition/pull/63) {submitted}
