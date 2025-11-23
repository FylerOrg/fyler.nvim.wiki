### Default options

```lua
{
  hooks = {},
  integrations = {
    icon = "mini_icons",
  },
  views = {
    finder = {
      close_on_select = true,
      confirm_simple = false,
      default_explorer = false,
      delete_to_trash = false,
      git_status = {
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
      icon = {
        directory_collapsed = nil,
        directory_empty = nil,
        directory_expanded = nil,
      },
      indentscope = {
        enabled = true,
        group = "FylerIndentMarker",
        marker = "│",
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

### Hooks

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

### Integrations.Icon

- **icon** is used to change icon provider as follows:

```lua
-- No icons
{ icon = "none" }

-- mini.icons
{ icon = "mini_icons" }

-- nvim-web-devicons
{ icon = "nvim_web_devicons" }

-- custom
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