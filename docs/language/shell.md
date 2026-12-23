# shell
# Questions
## how to update a symlink like `/usr/local/bin/prettier` 
```shell
❯ which prettier
/usr/local/bin/prettier
❯ ls -al /usr/local/bin/prettier
lrwxr-xr-x  1 root  wheel  45 Nov 28  2024 /usr/local/bin/prettier -> ../lib/node_modules/prettier/bin/prettier.cjs
# update sudo(root user)
❯ sudo npm install -g prettier@latest
# move into current user globally
❯ sudo rm /usr/local/bin/prettier
❯ sudo rm -rf /usr/local/lib/node_modules/prettier
❯ npm install -g prettier@latest

```

- the actually work pipeline

When you run prettier, the OS follows the `symlink`, reads the shebang( the first line in `prettier.cjs`), launches node (your JavaScript runtime), and passes `prettier.cjs` to node to execute.
