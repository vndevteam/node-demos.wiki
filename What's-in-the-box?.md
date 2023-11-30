## Table of contents

- [What's in the box ?](#)
  - [Renovate](#renovate)
  - [Github Actions](#github-actions)
  - [ESLint](#eslint)
  - [Prettier](#prettier)
  - [Husky](#husky)
  - [Lint-staged](#lint-staged)
  - [Commitizen](#commitizen)
  - [Commitlint](#commitlint)
- [References](#references)

---

### GitHub Actions

[GitHub Actions](https://github.com/features/actions) makes it easy to automate all your software workflows, now with world-class CI/CD. Build, test, and deploy your code right from GitHub. Make code reviews, branch management, and issue triaging work the way you want.

**CI workflow file**:
+ nestjs: [`.github/workflows/nestjs-auth-ci.yml`](../blob/main/.github/workflows/nestjs-ci.yml)
+ nestjs-auth: [`.github/workflows/nestjs-auth-ci.yml`](../blob/main/.github/workflows/nestjs-auth-ci.yml)

**Senmatic PR workflow file**: [`.github/workflows/check-semantic-prs.yml`](../blob/main/.github/workflows/check-semantic-prs.yml)

---

### ESLint

[ESLint](https://eslint.org/) is a fully pluggable tool for identifying and reporting on patterns in JavaScript.

**Configuration file**:
+ nestjs: [`.eslintrc.js`](../blob/main/nestjs/.eslintrc.js)
+ nestjs-auth: [`.eslintrc.js`](../blob/main/nestjs-auth/.eslintrc.js)

For more configuration options and details, see the [configuration docs](https://eslint.org/docs/user-guide/configuring).

---

### Prettier

[Prettier](https://prettier.io/) is an opinionated code formatter.

**Configuration file**:
+ nestjs: [`.prettierrc`](../blob/main/nestjs/.prettierrc)
+ nestjs-auth: [`.prettierrc`](../blob/main/nestjs-auth/.prettierrc)

For more configuration options and details, see the [configuration docs](https://prettier.io/docs/en/configuration.html).

---

### Husky

[Husky](https://github.com/typicode/husky) is a package that helps you create Git hooks easily.

**Configuration folder**: [`.husky`](../tree/main/.husky).

---

### Lint-staged

[Lint-staged](https://github.com/okonet/lint-staged) is a Node.js script that allows you to run arbitrary scripts against currently staged files.

**Configuration file**:
+ nestjs: [`package.json`](../blob/main/nestjs/package.json#L54-L61)
+ nestjs-auth: [`package.json`](../blob/main/nestjs-auth/package.json#L54-L61)

---

### Commitizen

[commitizen](https://github.com/commitizen/cz-cli) is a command line utility that makes it easier to create commit messages following the [conventional commit format](https://conventionalcommits.org) specification.

Use `git cz` instead of `git commit` to use commitizen.

[![Add and commit with Commitizen](https://github.com/commitizen/cz-cli/raw/master/meta/screenshots/add-commit.png)](https://github.com/commitizen/cz-cli/raw/master/meta/screenshots/add-commit.png)

**Configuration file**: [`package.json`](../blob/main/package.json#L18-L20).

---

### Commitlint

[commitlint](https://github.com/conventional-changelog/commitlint) checks if your commit messages meet the [conventional commit format](https://conventionalcommits.org).

**Configuration file**: [`commitlint.config.js`](../blob/main/commitlint.config.js#L1C36-L1C67).

In general, the pattern mostly looks like this:

```sh
type(scope?): subject  #scope is optional
```

Are you a good `commitizen`?

---

## References
- https://github.com/smarlhens/nest-boilerplate/tree/main