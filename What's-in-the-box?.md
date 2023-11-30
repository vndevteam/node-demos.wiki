## Table of contents

- [What's in the box ?](./)
  - [Commitizen](#commitizen)
  - [Commitlint](#commitlint)
- [References](#references)

### Commitizen

[commitizen](https://github.com/commitizen/cz-cli) is a command line utility that makes it easier to create commit messages following the [conventional commit format](https://conventionalcommits.org) specification.

Use `git cz` instead of `git commit` to use commitizen.

[![Add and commit with Commitizen](https://github.com/commitizen/cz-cli/raw/master/meta/screenshots/add-commit.png)](https://github.com/commitizen/cz-cli/raw/master/meta/screenshots/add-commit.png)

**Configuration file**: [`package.json`](https://github.com/vndevteam/nodejs-base-projects/blob/main/package.json#L18-L20).

### Commitlint

[commitlint](https://github.com/conventional-changelog/commitlint) checks if your commit messages meet the [conventional commit format](https://conventionalcommits.org).

**Configuration file**: [`commitlint.config.js`](../../../blob/main/commitlint.config.js#L1C36-L1C67).

In general, the pattern mostly looks like this:

```sh
type(scope?): subject  #scope is optional
```

Are you a good `commitizen`?

## References
- https://github.com/smarlhens/nest-boilerplate/tree/main