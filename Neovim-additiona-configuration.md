### LSP keymap example

``` lua
nnoremap <leader>m <Cmd>lua vim.lsp.buf.code_action()<CR>
nnoremap <silent> gd <Cmd>lua vim.lsp.buf.definition()<CR>
nnoremap <silent> <space>c <cmd>lua vim.lsp.buf.rename()<CR>
```

### Telescope

IWE works well with [telescope](https://github.com/nvim-telescope/telescope.nvim).

``` lua
nnoremap <silent> gf <Cmd>Telescope find_files<CR>
nnoremap <silent> gs <Cmd>Telescope lsp_workspace_symbols<CR>
nnoremap <silent> gS <Cmd>Telescope live_grep<CR>
nnoremap <silent> g/ <Cmd>Telescope live_grep<CR>
nnoremap <silent> gr <Cmd>Telescope lsp_references<CR>
nnoremap <silent> go <Cmd>Telescope lsp_document_symbols<CR>
nnoremap <silent> gr <Cmd>Telescope lsp_references<CR>
```

#### Example config

``` lua
{
    'nvim-telescope/telescope.nvim',
    config = function()
        local actions = require("telescope.actions")
        require('telescope').setup {
            defaults = {
              mappings = {
                 i = {
                   ["<esc>"] = actions.close
                 },
              },
            },
            extensions = {
              ["ui-select"] = {
                require("telescope.themes").get_dropdown {
                    winblend = 30,
                    border = false,
                    previewer = false,
                    prompt_prefix = "  ",
                    layout_strategy = "cursor",
                    layout_config = {
                        width = 35,
                        height = 7,
                    },
                }
              }
            },
            pickers = {
                tags = {},
                lsp_references = {
                    show_line = false,
                    trim_text = false,
                    include_declaration = true,
                    include_current_line = true,
                    theme = "dropdown",
                    layout_strategy = "horizontal",
                    layout_config = {
                      horizontal = {
                        prompt_position = "top",
                        prompt_height = 1,
                        results_height = 10,
                        preview_width = 0.7,
                        width = 0.9,
                        height = 0.9,
                        },
                      },
                },
                git_files = {
                    fname_width = 0,
                    layout_config = {
                      horizontal = {
                        prompt_position = "top",
                        preview_width = 0.7,
                        width = 0.9,
                        height = 0.9,
                        },
                      },
                },
                find_files = {
                    fname_width = 0,
                    layout_config = {
                      horizontal = {
                        prompt_position = "top",
                        preview_width = 0.7,
                        width = 0.9,
                        height = 0.9,
                        },
                      },
                },
                lsp_document_symbols = {
                    fname_width = 0,
                    symbol_width = 100,
                    symbol_type_width = 0,
                    symbol_line = false,
                    layout_config = {
                      horizontal = {
                        prompt_position = "top",
                        preview_width = 0.7,
                        width = 0.9,
                        height = 0.9,
                        },
                      },
                },
                lsp_workspace_symbols = {
                    fname_width = 0,
                    symbol_width = 100,
                    symbol_type_width = 0,
                    symbol_line = false,
                    layout_config = {
                      horizontal = {
                        preview_width = 0.5,
                        width = 0.9,
                        height = 0.9,
                        },
                      },
                }
            }
        }
        require("telescope").load_extension("ui-select")
    end
},
```

### Recommeded setup

- [Neovide](https://neovide.dev) is a simple, no-nonsense, cross-platform graphical user interface for Neovim.
- [Render markdown](https://github.com/MeanderingProgrammer/render-markdown.nvim)
