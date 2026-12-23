# nvm

# Questions
## Why do I have a .nvm directory and Node v24.1.0 from it, yet running nvm in Fish says fish: Unknown command: nvm?
```shell
❯ /Users/d3/.nvm/versions/node/v24.1.0/lib
└── (empty)
❯ nvm
fish: Unknown command: nvm
```
Because `nvm` is a POSIX shell function (Bash/Zsh), not a standalone executable—and your terminal is running fish, where `nvm` hasn't been loaded or bridged.

## What's a POSIX shell function 
`nvm.sh` is written for `sh/bash/zsh`.

A POSIX-compatible shell is a command-line shell that implements the POSIX Shell Command Language standard (IEEE Std 1003.1)—a portable baseline specification for syntax, built-ins, quoting, expansion, and scripting behavior across Unix-like systems.

`fish` prioritized ergonomics, predictability, and modern syntax over strict backward compatibility with Bourne-shell scripts.



## What's fish's role 
fish (Friendly Interactive Shell) is a standalone command-line shell executable—just like bash, zsh, or sh.

Shells (fish, bash, zsh, sh) are real binaries on disk that parse commands, manage jobs, and execute scripts.

nvm is not a standalone executable by default—it’s a script/function meant to be sourced inside POSIX-compatible shells (sh/bash/zsh), which is why fish doesn't recognize it automatically.

