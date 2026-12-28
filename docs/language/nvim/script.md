# Script Concepts in VIM

# 1. vimscript

## 1.1 keywords

`<>` is a key notation used to represent one key

A `<Plug>(Name)` is a plugin-defined pseudo-key sequence that should be unique to avoid collisions.

`nnoremap` means: **create a normal-mode mapping that does not recursively remap keys**. `nnoremap <LocalLeader>o <Plug>(LinkVim-Open)` In normal mode, pressing `<LocalLeader>o` should execute `<Plug>(LinkVim-Open)` without interpreting that right-hand side through other mappings.

`:LinkOpen<CR>` means:

- `:` — enter Vim’s command mode
- `LinkOpen` — run the command with that name
- `<CR>` — press Enter to execute it

`command!` — define or replace a user command

### 1.2 call vim function

`call linkvim#x#open#open()`:

- `call` invokes a Vimscript function.

- `linkvim` — namespace
- `x` — subnamespace
- `open` — module name
- `open` — function name
- `()` — no arguments
- `#` — namespace separator and autoload trigger

Vim sees this function name and loads: `autoload/linkvim/x/open.vim`, It then executes: `function! linkvim#x#open#open() abort`.

`autoload` is a Vim convention folder for functions.

# 2. lua script
