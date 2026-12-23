# Commands

- How to redo the `u`

```shell 
Ctrl + r
```

- How to check Warning message 
```shell 
:Trouble diagnostics toggle
```

- How to jump from an opening bracket to the closing one? ]

```shell
%

```

## File Explorer: Snacks.nvim

- Normal Command

| Key     |Action                                 |
| ------- | ------------------------------------ |
| `Enter` | Open / expand folder                    |
| `l`     | Open / expand folder (common in netrw-style explorers) |
| `h`     | Collapse folder / go to parent               |
| `j`     | Move cursor down                         |
| `k`     | Move cursor up                     |
| `?` | Open keybind map |
| `a` | add new file or folder(end with `/`) |

- How can I set the javascript folder as the current working directory in Neovim's file explorer?

C (uppercase), but get error : `E21: Cannot make changes, 'modifiable' is off`. `modifiable` here means that the Explorer buffer is read-only (modifiable = off). from `?` know that `tcd` — change tab-local working directory.

- How to know which app am I using as the Explorer?

```shell
:set filetype?  # in the explorer 
:Lazy # search for `snacks.nvim`
```
```

