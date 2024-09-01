This document contains information that is supplementary to the `README.md` file in each of the custom GitHub action projects maintained by [fish-shop](https://github.com/fish-shop).

## Dependency graph

The diagram below indicates dependencies between [fish-shop](https://github.com/fish-shop) actions and some external dependencies. A solid line indicates an explicit dependency (i.e. one declared and satisfied directly within the action file itself) and a dotted line represents an implicit dependency (i.e. those not directly satisfied by an action but which _must_ be satisfied in a workflow for the action to function correctly).

The only external dependency required by all but one of the actions maintained by [fish-shop](https://github.com/fish-shop) is [fish shell](https://fishshell.com). This can be installed in a workflow step using the [fish-shop/install-fish-shell](https://github.com/fish-shop/install-fish-shell) action.

```mermaid
graph LR
    classDef action stroke:#00f
    classDef external stroke:#bada55

    id1(install-fish-shell)
    id2(install-plugin)
    id3(install-plugin-manager)
    id4(syntax-check)
    id5(run-fishtape-tests)
    id6(indent-check)

    id2:::action & id3:::action & id4:::action & id5:::action & id6:::action -.-> fish:::external
    id1:::action 

    id2 --> id3
    id5 --> id2

```

> [!NOTE]
> Command dependencies have been omitted for brevity. For example, [fish-shop/install-fish-shell](https://github.com/fish-shop/install-fish-shell) requires `bash` and `brew` when running on a `macOS`-based runner and `bash`, `sudo`, `apt-add-repository`, and `apt-get` when running on a `ubuntu`-based runner. Such dependencies are satisfied by GitHub-hosted runners and are therefore not included in the diagram above. 🚀

## Versioning scheme

All custom GitHub actions follow the [Semantic Versioning 2.0.0](https://semver.org) scheme with the addition of a leading `v` prefix. Each release is tagged with a `vMAJOR.MINOR.PATCH` tag (e.g. `v1.0.0`). In addition, each project contains a workflow which automatically updates matching `vMAJOR.MINOR` and `vMAJOR` tags to the same commit as that of the `vMAJOR.MINOR.PATCH` tag. This allows users the freedom to specify an exact version in a workflow (e.g. `v1.0.0`), a version with only major and minor numbers (e.g. `v1.0`), or a version with only a major number (e.g. `v1`). The latter two options would result in workflow runs automatically using the latest available version of the action with a matching major and minor version number or matching major version number respectively.

The branching/tagging model can be visualised like this:

```mermaid
%%{init: { 'theme': 'default' , 'themeVariables': {
    'git0': '#4585ed',
    'git1': '#edad45'
} } }%%
gitGraph
    commit
    branch feature
    commit
    commit
    commit
    checkout main
    merge feature tag: "v1.0.0"
    branch another-feature
    commit
    commit
    commit
    checkout main
    merge another-feature tag: "v1.1.0, v1.1, v1"
    checkout main
```

> [!TIP]
> For improved security we recommend that workflow authors use a commit hash when specifying the version of an external GitHub action in a workflow (such as those provided by [fish-shop](https://github.com/fish-shop)) with an optional comment indicating the version tag. For example:
>
> ```yaml
> uses: fish-shop/install-fish-shell@ a138cde6621a975172321d698e3bb025ff2f2004 # v1.0.15
>   ...
> ```
> Git tags are _mutable_ and could be manipulated by a bad actor without your knowledge (e.g. `v1.0.0` today may not reference the same commit as it did at some other point in time). Commit hashes on the other hand are unique and immutable. Relying on mutable git tags introduces the potential for exfiltration of sensitive information in some circumstances, such as might be obtained from environment variables in your workflow runner.
>
> Consider [keeping your dependencies updated automatically with Dependabot version updates](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates) to make the process of using commit hashes easier.

## Repository ruleset

New [fish-shop](https://github.com/fish-shop) projects should use our [custom ruleset](https://github.com/user-attachments/files/16738353/default.json) to enforce protections on the _default_ repository branch. The configuration of this ruleset is detailed in the sections that follow.

### Bypass list

- Organisation admin - Always allow
- Repository admin - Allow for pull requests only

### Targets

- Default branch

### Branch rules

- Restrict creations
- Restrict deletions
- Require signed commits
- Require a pull request before merging
  - Require 1 approval
  - Dismiss stale pull request approvals when new commits are pushed
  - Require review from Code Owners
  - Require approval of the most recent reviewable push
  - Require conversation resolution before merging
- Require status checks to pass
  - Require branches to be up to date before merging
  - _No_ required checks (these should be specified when importing the ruleset)
- Block force pushes