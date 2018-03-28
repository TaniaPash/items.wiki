# General information

Current release system of the app is automatic [Semantic-release system](https://github.com/semantic-release/semantic-release#-semantic-release)

Following [Angular Commit Message Convention](https://github.com/angular/angular.js/blob/master/DEVELOPERS.md#-git-commit-guidelines) (by default), semantic-release determines the type of changes in the codebase by analyzing of **commit messages** and determines the next [semantic version](https://semver.org/) number strictly following the [Semantic Versioning specification](https://semver.org/#semantic-versioning-specification-semver).

**Semantic-release** executes on the **Travis** after successful build on the branch master.

Therefore with merging a pull request or merging from another branch into master Travis build will be triggered and runs the semantic-release command to publish new release version depending on recent commits on working branch.

*more information about release steps you can find [here](https://github.com/semantic-release/semantic-release#release-steps)*


# Commit Message Format
```
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```
   * `<type>` - a release type, that tells what impact the commit type have
   * `<scope>` - *optional* and should specify the place of the commit change 
   * `<subject>` - a description of change
   * `<body>` - *optional* and should include the motivation for the change and contrast this with previous behavior.
   * `<footer>` - should contain any information about **Breaking Changes**

| Commit message |Purpose| Release type| Example| Release version|
|:---------------|:------|:------------|:-------|:---------------|
| `fix: <subject>`|to fix a bug|Patch Release|`fix: stop graphite breaking when too much pressure applied`| v0.0.1|
| `feat:  <subject>` |to add new feature|Feature (Minor) Release  |`feat: add 'graphiteWidth' option`| v0.1.0|
| `perf:  <subject>`<br> <BLANK LINE> <br> `BREAKING CHANGE: <description of improvements>`|to determine breaking API changes or break the existing usage of the library|Breaking (Major) Release | `perf(pencil): remove graphiteWidth option` <br> <BLANK LINE> <br> `BREAKING CHANGE: The graphiteWidth option has been removed.`<br> `The default graphite width of 10mm is always used for performance reasons.`| v1.0.0
|free commit message|code refactoring that should not trigger release system <br> (delete comment line, change readme.md or tests)|-|-|-|

*default release version in this example is v0.0.0*

#### Additional information

- [Semantic-release](https://github.com/semantic-release/semantic-release#-semantic-release) - general information about system;
- [Semantic Versioning Convention](https://semver.org/);
- [Semantic Versioning](https://blog.greenkeeper.io/introduction-to-semver-d272990c44f2) - informative article;
- [Angular Commit Message Convention](https://github.com/angular/angular.js/blob/master/DEVELOPERS.md#-git-commit-guidelines) - you could find here useful additional types for commit messages.

