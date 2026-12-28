# [link.nvim](https://github.com/qadzek/link.vim)

# 1. [Bugs](https://github.com/doorstop-dev/doorstop#installation)

## 1.1 `:LinkOpen` leaves `%5C` in external URLs with fragments

In Markdown, Vim, shell, `#` is treated as a special character, somewhere before the URL is opened, when the url is passed to a shell/command - a `\` gets placed in front of `#` to escape.

When the string `\#` is passed to the browser, the backslash is automatically converted to its ASCII hex code:`%5C` (percent-encoding, also called url enoding, is a way to safely represent special or reserved characters inside a URL by replacing them with a % sign followed by their two-digit hexadecimal (base-16) ASCII/UTF-8 byte value.)

`gx` passes the URL cleanly using Neovim’s built-in opener (`vim.ui.open`), without adding a `\` before `#`.
