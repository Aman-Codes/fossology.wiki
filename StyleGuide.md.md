# Code style and conventions

We are following the [Airbnb JavaScript Style Guide](https://airbnb.io/javascript/react/) for this project.

[ESlint](https://eslint.org/docs/rules/) (a pluggable and configurable linter tool) and [Prettier](https://prettier.io/docs/en/) (an opinionated code formatter) are used to enforce the style guide.

## Before making any pull request one should:

- Run `yarn js:fix` to fix all auto fixable ESlint errors and warnings

- Run `yarn test:js` to test that all the errors and warnings

- Run `yarn test` to run all react test

- Ensure that your commit contains a Signed-off-by line, also known as the **[Developer Certificate of Origin (DCO)](https://www.kernel.org/doc/Documentation/process/submitting-patches.rst)**

- Ensure that you have added your name and email in the license headers of all the files that you have modified.

## General Naming Convention

In the code and documentation prefer non-offensive terminology, for example:

- `allowlist` / `denylist` (instead of `whitelist` / `blacklist`)
- `primary` / `replica` (instead of `master` / `slave`)
- `openbox` / `closedbox` (instead of `whitebox` / `blackbox`)