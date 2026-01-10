## structure

```lua
require("fyler").setup({
  hooks = {
    -- hooks
  },

  integrations = {
    -- integrations
  },

  views = {
    -- view
  },
})
```

<details>

<summary>
  Default values
</summary>

```lua
{
  hooks = {},
  integrations = {
    icon = "mini_icons",
    winpick = {
      provider = "none",
      opts = {},
    },
  },
  views = {
    finder = {
      close_on_select = true,
      confirm_simple = false,
      default_explorer = false,
      delete_to_trash = false,
      columns = {
        git = {
          enabled = true,
          symbols = {
            Untracked = "?",
            Added = "+",
            Modified = "*",
            Deleted = "x",
            Renamed = ">",
            Copied = "~",
            Conflict = "!",
            Ignored = "#",
          },
        },
      },
      icon = {
        directory_collapsed = nil,
        directory_empty = nil,
        directory_expanded = nil,
      },
      indentscope = {
        enabled = true,
        markers = {
          { "│", "FylerIndentMarker" },
          { "└", "FylerIndentMarker" },
        },
      },
      mappings = {
        ["q"] = "CloseView",
        ["<CR>"] = "Select",
        ["<C-t>"] = "SelectTab",
        ["|"] = "SelectVSplit",
        ["-"] = "SelectSplit",
        ["^"] = "GotoParent",
        ["="] = "GotoCwd",
        ["."] = "GotoNode",
        ["#"] = "CollapseAll",
        ["<BS>"] = "CollapseNode",
      },
      mappings_opts = {
        nowait = false,
        noremap = true,
        silent = true,
      },
      follow_current_file = true,
      watcher = {
        enabled = false,
      },
      win = {
        border = vim.o.winborder == "" and "single" or vim.o.winborder,
        buf_opts = {
          filetype = "fyler",
          syntax = "fyler",
          buflisted = false,
          buftype = "acwrite",
          expandtab = true,
          shiftwidth = 2,
        },
        kind = "replace",
        kinds = {
          float = {
            height = "70%",
            width = "70%",
            top = "10%",
            left = "15%",
          },
          replace = {},
          split_above = {
            height = "70%",
          },
          split_above_all = {
            height = "70%",
            win_opts = {
              winfixheight = true,
            },
          },
          split_below = {
            height = "70%",
          },
          split_below_all = {
            height = "70%",
            win_opts = {
              winfixheight = true,
            },
          },
          split_left = {
            width = "30%",
          },
          split_left_most = {
            width = "30%",
            win_opts = {
              winfixwidth = true,
            },
          },
          split_right = {
            width = "30%",
          },
          split_right_most = {
            width = "30%",
            win_opts = {
              winfixwidth = true,
            },
          },
        },
        win_opts = {
          concealcursor = "nvic",
          conceallevel = 3,
          cursorline = false,
          number = false,
          relativenumber = false,
          winhighlight = "Normal:FylerNormal,NormalNC:FylerNormalNC",
          wrap = false,
          signcolumn = "no",
        },
      },
    },
  },
}
```

</details>

## hooks

- **on_highlight** is used to change highlight groups with more control over colors.

```lua
on_highlight = function(highlight_groups, palette)
  highlight_groups.FylerIndentMarker = { fg = palette.white }
  -- Rest of them can change similarly
end
```

- **on_delete** is used to call some action when fyler deletes any item.

```lua
on_delete = function(path)
  print('DELETED: ' .. path) -- You can do anything whenever an item deleted
end
```

- **on_rename** is used to call some action when fyler renames any item.

```lua
on_rename = function(src, dst)
  print('RENAMED: ' .. src .. ' > ' .. dst) -- You can do anything whenever an item Renamed
end
```

## integrations

This table is used to define integrations with other plugins(only supported ones) as follows.

### integrations.icon

Icon provider for file and directory icons.

```lua
integrations = {
  icon = "mini_icons",  -- default
}
```

Providers:

- `"mini_icons"`: Uses [nvim-mini/mini.icons](https://github.com/nvim-mini/mini.icons) (default)
- `"nvim_web_devicons"`: Uses [nvim-tree/nvim-web-devicons](https://github.com/nvim-tree/nvim-web-devicons)
- `"vim_nerdfont"`: Uses [lambdalisue/vim-nerdfont](https://github.com/lambdalisue/vim-nerdfont)
- `"none"`: Disables icons
- Custom function:

```lua
{
  icon = function(item_type, path)
    if item_type == "directory" then
      return "D", "FylerFSDirectoryIcon"
    else
      return "F", "FylerFSDirectoryIcon"
    end
  end
}
```

### integrations.winpick

Window picker for selecting which window to open files in (split kinds).

```lua
integrations = {
  winpick = "none",  -- or { provider = "none", opts = {} }
}
```

Providers:

- `"none"`: Always opens in the last used window (default)
- `"builtin"`: Floating labels on windows. Options: `chars` (default: `"asdfghjkl;"`)
- `"nvim-window-picker"`: Uses [s1n7ax/nvim-window-picker](https://github.com/s1n7ax/nvim-window-picker). `opts` is passed to its `pick_window()` function.
- `"snacks"`: Uses [folke/snacks.nvim](https://github.com/folke/snacks.nvim) picker. `opts` is passed to `snacks.picker.util.pick_win()`.
- Custom function: `function(win_filter, onsubmit, opts)`
  - `win_filter`: list of window IDs to exclude from selection (e.g. the fyler window)
  - `onsubmit`: callback function, call with selected window ID or nil to cancel
  - `opts`: the `opts` table from the winpick config

Custom winpick function example:

```lua
integrations = {
  winpick = function(win_filter, onsubmit, opts)
    local winid = do_something_to_get_winid()
    onsubmit(winid)
  end,
  opts = {}, -- this is what is passed as opts to the above function
}
```

## view

This is common configuration among all available views.

```lua
{
  mappings = {
    -- Mappings can be defined in the following format.
    -- [<key>] = string|fun(self: Finder)

    -- String will be mapped to existing action
    ["<key>"] = "<action_name>",

    -- function will be mapped to standalone action
    ["<key>"] = function(self)
      -- you custom logic
    end
  },

  -- Options that will be passed down to vim.keymap.set(<mode>, <key>, <string|function>, <mappings_opts>) -- See: vim.keymap.set
  mappings_opts = {
    ["<option>"] = "<value>"
  },

  -- View window can be customized in the following format
  win = {
    -- See: winborder
    border = "<border>",

    -- See: nvim_set_option
    buf_opts = { ... },

    -- Define type of window kind:
    -- - float
    -- - replace
    -- - split_left
    -- - split_left_most
    -- - split_above
    -- - split_above_all
    -- - split_right
    -- - split_right_most
    -- - split_below
    -- - split_below_all
    kind = "<kind>",

    -- Define new kind or overwrite existing kind
    kinds = {
      ["<kind_name>"] = { ... }
    },

    -- See: nvim_set_option
    win_opts = {}
  }
}
```

> [!NOTE]
> **Some useful links**
>
> - [Discussion 177](https://github.com/A7Lavinraj/fyler.nvim/discussions/177)
> - [Discussion 241](https://github.com/A7Lavinraj/fyler.nvim/discussions/241)

## views.finder

```lua
{
  -- Automatically close when a file open with finder
  close_on_select = "<boolean>",

  -- Skips confirmation for simple edits with following condition:
  -- CREATE <= 5 && DELETE == 0 && MOVE <= 1 && COPY <= 1
  confirm_simple = "<boolean>",

  -- Replace NETRW with finder
  default_explorer = "<boolean>",

  -- Delete to trash
  -- NOTE: This feature is still in experimental state
  delete_to_trash = "<boolean>",

  -- default: { "git", "diagnostic" }
  columns_order = { "<column_name_1>", "<column_name_2>" },

  columns = {
    git = {
      -- enable/disable git status column
      enabled = "<boolean>",

      -- symbols mapping for following:
      -- - Untracked
      -- - Added
      -- - Modified
      -- - Deleted
      -- - Renamed
      -- - Copied
      -- - Conflict
      -- - Ignored
      symbols = {
        ["<type>"] = "<string>"
      }
    },

    diagnostic = {
      -- enable/disable diagnostic column
      enabled = "<boolean>",

      -- symbols mapping for following:
      -- - Error
      -- - Warn
      -- - Info
      -- - Hint
      symbols = {
        ["<type>"] = "<string>"
      }
    },
  },

  -- Overwrite directory icons for different states
  icon = {
    directory_collapsed = "<icon>",
    directory_empty = "<icon>",
    directory_expanded = "<icon>",
  },

  -- Indentation guides
  indentscope = {
    -- Enable/disable git status column
    enabled = "<boolean>",

    -- Markers used for indentation
    markers = { 
      { "<icon>", "<string>" },
      { "<icon>", "<string>" },
    },
  },

  -- Auto focus current file
  follow_current_file = "<boolean>",

  -- File system watching
  watcher = {
    enabled = "<boolean>",
  },
}
```