_Also written for AI coding agents._

`CHANGELOG.md` is the record of user-visible changes between releases. Every pull request that changes behaviour, adds or removes functionality, or fixes a bug should come with an entry. Entries go under the `[main]` heading, in the `Added`, `Changed`, `Fixed` or other existing subsections, in the style of the entries already there.

### Audience

The changelog is read by three groups of people:

 - **Users** of igraph, through any of its interfaces, are the largest group. They want to know whether a change affects their work. Name the function, and say what was wrong and under what circumstances.
 - **Developers who build on C/igraph**, in particular the maintainers of the high-level interfaces. They need API, ABI and behaviour changes spelt out, including new, deprecated and removed functions.
 - **Packagers**, who include igraph in Linux distributions, Homebrew, vcpkg, conda and similar. They need to know about build system, dependency and versioning changes.

Write for these readers first, before igraph developers. Implementation details that do not matter to these readers belong in the commit message.

### Version in which a bug was introduced

For bug fixes, mention the release in which the bug first appeared, so that users can tell whether the versions they used were affected. If the bug has been present since the function was added, say that instead.

Only mention a version when it is certain. No version is better than a wrong one. Tracking down the origin of a bug can take time: `git blame` and `git log -S` point at the last change to a line, which is often a refactoring or reformatting, and parts of igraph's history cannot be bisected. For bugs older than 0.10, the exact version is no longer of practical interest.

### Who writes what

The author of a change writes the entry; maintainers may polish or override it when merging. Reviewers may comment on an entry, but do not write it. Maintainers also add credit to external contributors when merging, after agreeing with the contributor on how they wish to be named.

Commits that only update the changelog use the `chore:` prefix.
