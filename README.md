<h1 align="center">nvim-config</h1>

<p align="center">
  <strong>My Neovim configuration in Lua: lazy.nvim, the built-in LSP client, Telescope, nvim-tree, Copilot and a Python debugger. Published as it is, so take what is useful.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/meysam81/nvim-config?style=flat-square"></a>
  <a href="https://developer.mend.io/github/meysam81/nvim-config"><img alt="Renovate" src="https://img.shields.io/badge/renovate-enabled-1f8b4c?logo=renovatebot&logoColor=white&style=flat-square"></a>
</p>

This is my daily setup, not a distribution, and it has no releases. It suits someone who writes
Go, TypeScript, Vue, Astro, Lua or Python and wants a short config to read and copy from. Each
plugin has its own file in [`lua/plugins/`](lua/plugins/), and the keymaps sit next to the plugin
they belong to.

## What is in it

- Neovim 0.11 or newer: the LSP setup uses `vim.lsp.config` and `vim.lsp.enable`.
- Plugins, managed by [lazy.nvim](https://github.com/folke/lazy.nvim) (bootstrapped by `init.lua`):
  nvim-tree, Telescope, bufferline, nvim-lspconfig, nvim-cmp with LuaSnip, gitsigns, vim-fugitive,
  copilot.vim, nvim-dap with dap-ui and dap-python, Comment.nvim and sort.nvim.
- Language servers: gopls, ts_ls, vue_ls, lua_ls, tailwindcss, astro and pyright. They are not
  installed by the config; there is no mason.nvim.
- Format on save for Go (with organize imports), Lua, Vue, TypeScript and JavaScript.
- Debugging is set up for Python only. A `.nvim-dap.lua` in the project directory is loaded if it
  exists.

## Install

`setup.sh` supports macOS, Fedora and Debian or Ubuntu. It installs Neovim, ripgrep, fd and
lua-language-server, Node.js and Go if missing, gopls and the TypeScript, Vue, Tailwind and Astro
servers (the last four with `bun`, if you have it), and FiraCode Nerd Font. It appends to your
shell rc file and moves an existing `~/.config/nvim` to `~/.config/nvim.bak`, replacing any older
backup there. It does not install pyright and does not check the Neovim version. Read it before
you run it:

```sh
./setup.sh
```

Or copy `init.lua` and `lua/` into `~/.config/nvim/` yourself. Plugins install on first launch.
Run `:Copilot auth` once if you use Copilot.

## Keys

The leader key is `Space`. These are the bindings this config adds; the full cheatsheet, plugin
defaults included, is in [CHEATSHEET.md](CHEATSHEET.md).

| Keys                                      | Action                                                                        |
| ----------------------------------------- | ----------------------------------------------------------------------------- |
| `Ctrl+n`, `Space e`                       | Toggle the file tree, focus it                                                |
| `Ctrl+p`, `Space fg`, `Space fb`          | Find files, live grep, buffers (Telescope; hidden and ignored files included) |
| `Space fr`                                | LSP references in Telescope                                                   |
| `Tab`, `Shift+Tab`                        | Next, previous buffer                                                         |
| `Space x`, `Space xo`, `xl`, `xr`         | Close this buffer, the others, the ones to the left, to the right             |
| `Space 1` to `Space 5`                    | Go to buffer 1 to 5                                                           |
| `gd`, `gr`, `gi`, `K`                     | Definition, references, implementation, hover                                 |
| `Space rn` (or `F2`), `Space ca`          | Rename, code action                                                           |
| `[d`, `]d`                                | Previous, next diagnostic                                                     |
| `Ctrl+Space`, `Enter`, `Tab`, `Shift+Tab` | Completion: open, confirm, next, previous                                     |
| `Ctrl+j`, `Ctrl+]`, `Ctrl+k`, `Ctrl+\`    | Copilot: accept, next, previous, dismiss (insert mode)                        |
| `]c`, `[c`                                | Next, previous git hunk                                                       |
| `Space hp`, `hs`, `hr`, `hb`              | Preview, stage, reset hunk; blame line                                        |
| `Space gs`, `gc`, `gp`, `gl`, `gd`        | Git status, commit, push, log, diff split (fugitive)                          |
| `F5`, `F10`, `F11`, `F12`                 | Debug: continue or start, step over, into, out                                |
| `Space b`, `Space B`                      | Toggle breakpoint, conditional breakpoint                                     |
| `Space dr`, `du`, `dc`                    | Open REPL, toggle DAP UI, run the Python debug config                         |
| `Ctrl+/`                                  | Toggle comment (line or selection)                                            |
| `:Sort`                                   | Sort the selection (sort.nvim)                                                |
| `Space t`, `Esc` in a terminal            | Terminal in a split, back to normal mode                                      |
| `Space q`                                 | Close the quickfix list                                                       |
| `Space qq`, `qw`, `qf`                    | Quit all, save all and quit, force quit                                       |
| `<` and `>` in visual mode                | Indent and keep the selection                                                 |
| `p` in visual mode                        | Paste without replacing the register                                          |

## License

[Apache-2.0](LICENSE).

---

If a config like this saved you some digging, a [star](https://github.com/meysam81/nvim-config) helps
other people find it.
