# @bruits/sampo-darwin-arm64

## 0.27.0 — 2026-12-19

### Minor changes

- [a3ab008](https://github.com/vitaliytv/sampo/commit/a3ab008cad5d7ab652520f048258ccc2a55ad4cd) Added `packages.mirrored`, for packages that always carry a parent's exact version, such as the per-platform npm packages of a binary. A mirror is released with its parent and repeats its changelog section, and it stays out of the `sampo add` and `sampo pre` prompts, the release PR, and GitHub releases. — Thanks @goulvenclech!
- [fb27b17](https://github.com/vitaliytv/sampo/commit/fb27b1706a1c6be061e80c95d8a2fae6350ca68c) **⚠️ breaking change:** Changed `fixed` groups, and Maven modules that inherit their parent's version, so that a member released only because a package outside its group changed gets a patch, like any dependent, instead of that package's bump level. A package can now belong to several `fixed` and `linked` groups, and when a group raises a package above its own changesets, the package's changelog says which kind of group raised it, `automatic_entries = "collapse"` included. — Thanks @goulvenclech!

## 0.23.0 ... 0.26.0 — 2026-12-06

Version bump only, to follow other packages.

## 0.22.0 — 2026-10-09

### Minor changes

- Bumped due to fixed dependency group policy

