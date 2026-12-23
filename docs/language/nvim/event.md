# Event 
## autocommand event
### `BufWritePre`
The Neovim autocommand event that fires right before a buffer is written to disk (`:w`);

When `format_on_save` is enabled, `conform.nvim` intercepts the save, runs the mapped formatter, applies the text edits to the buffer, and then lets the write finish—so the file on disk matches the formatted buffer.


