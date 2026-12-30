# archnav

Read `CLAUDE.md` first: it covers the architecture, the search engine and the build.

## Code Review Rules

### The index and the user's files

- Treat anything that could delete or rewrite a user's config or index without being asked to as P1. A config file that fails to parse is never overwritten.

### Dependency updates

- For a major update, or a minor one below 1.0, read the release notes of every version in between and check each place `src/`, `qml/` or `build.rs` uses the package.
- For an update to a GitHub Action, compare the inputs and outputs the files in `.github/` use with the new version, and check whether it needs another runner, Node version or token permission. Actions stay pinned to a full commit hash with the version in a comment.
- `cxx` and `cxx-gen` must move together. Treat an update of only one as P1: the final link fails with undefined `cxxbridge1$...` symbols.
