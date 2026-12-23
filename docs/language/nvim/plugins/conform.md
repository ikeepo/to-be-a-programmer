# [conform.nvim](https://github.com/stevearc/conform.nvim)
formatter plugin for Neovim.
# Questions 
## prettier vs conform.nvim
Prettier is the actual formatter (the engine that rewrites code), while `conform.nvim` is a Neovim plugin that orchestrates and runs formatters (including Prettier) inside Neovim.

`Prettier` = the worker who knows how to reformat web files.

`conform.nvim` = the dispatcher in Neovim who sends each file type to the right worker when you press save.

