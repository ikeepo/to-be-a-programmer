# Prettier

[Prettier](https://prettier.io/docs/#footnotes) is an opinionated code formatter with support for different ** supported languages** and syntaxes.

It removes all original styling\* and ensures that all outputted code conforms to a consistent style.

# Best Practice

## Insert semiconlons on save in NeoVim

Prettier (for the semicolon rule) paired with conform.nvim (to run it on BufWritePre)

```shell
# install prettier project-local preferred
npm install -D prettier
## Verify
prettier --version
which prettier
## Define Repo Rules, so nvim/cli/ci share the same formatting rules
.prettierrrc.json # Configures how Prettier formats code (overrides Prettier's default style options).
.prettierignore # Configures which files or directories Prettier skips (similar to .gitignore).
## wire conform.nvim
        format_on_save = {
        formatters_by_ft = {
## Align Linting & Verify:you want one tool to own formatting (Prettier) and the linter to stop enforcing conflicting style rules
npm install -D eslint-config-prettier

# Flat config (eslint.config.js / eslint.config.mjs)
import eslintConfigPrettier from 'eslint-config-prettier/flat'
extends: [
eslintConfigPrettier,
]

```

# Questions

## What's the [role](./prettier.md) of `conform.nvim`?

## Why doesn't Prettier support Python, Rust, C++, etc.?

Prettier focuses almost exclusively on web development languages and formats rather than systems or general-purpose backend languages like Python, Rust, or C++.

Those Languages Already Have Native, Standard Formatters(rustfmt, Black, Ruff, clang-format), Prettier was created to end style debates in JavaScript, where no single official formatter existed.

## How does the formatter work?

At the logical/functional level, yes: almost every code formatter acts as a transformation old text → formatted text (often implemented by parsing into an AST/IR and reprinting from scratch, as Prettier does).

## [How](https://prettier.io/docs/comparison) does it compare to ESLint/TSLint/stylelint, etc.?

use Prettier for formatting and linters for catching bugs!

## [Plugins](https://prettier.io/docs/plugins) are ways of adding new languages or formatting rules to Prettier.
