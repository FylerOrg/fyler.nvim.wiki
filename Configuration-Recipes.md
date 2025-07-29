A place to deeply explore configuration options.

## Table Of Contents

- [Mappings](#mappings)
  - [Mapping to `<leader>e` to toggle explorer view](#mapping-to-leadere-to-toggle-explorer-view)
- [Views](#views)
  - [Keep explorer open on selecting a file](#keep-explorer-open-on-selecting-a-file)
  - [Auto confirm simple file system changes](#auto-confirm-simple-file-system-changes)
  - [Hijack NETRW with `Fyler.explorer`](#hijack-netrw-with-fylerexplorer)
  - [Disable `Git status`](#disable-git-status)
  - [Change `indentscope` marker and color](#change-indentscope-marker-and-color)

## Mappings

### Mapping to `<leader>e` to toggle explorer view

If you'd prefer `fyler.explorer` window to be toggled. If you use [Lazy.nvim](https://github.com/folke/lazy.nvim) plugin manager then use

```lua
{
  "A7Lavinraj/fyler.nvim",
  opts = {
    views = {
      mappings = {
        explorer = {
          ["<leader>e"] = "CloseView"
        }
      }
    }
  }
  keys = {
    { "<leader>e", "<cmd>Fyler.nvim<cr>", desc = "Fyler.nvim" }
  }
}
```

Otherwise you use

```lua
local fyler = require("fyler")

fyler.setup {
  views = {
    mappings = {
      explorer = {
        ["<leader>e"] = "CloseView"
      }
    }
  }
}

vim.keymap.set("n", "<leader>e", "<cmd>Fyler<cr>", { desc = "Fyler.nvim" })
```

## Views

### Keep explorer open on selecting a file

If you prefer not to close explorer whenever a file gets selected.

```lua
{
  views = {
    explorer = {
      close_on_select = false
    }
  }
}
```

### Auto confirm simple file system changes

If you prefer to skip confirmation window for simple edits as follows

- At most 0 `DELETE` actions.
- At most 1 `MOVE` actions.
- At most 5 `CREATE` actions.

```lua
{
  views = {
    explorer = {
      confirm_simple = true
    }
  }
}
```

### Hijack NETRW with `Fyler.explorer`

If you prefer to use `fyler.explorer` instead of NETRW.

```lua
{
  views = {
    explorer = {
      default_explorer = true
    }
  }
}
```

### Disable `Git status`

If you prefer to disable git statuses.

```lua
{
  views = {
    explorer = {
      git_status = false
    }
  }
}
```

### Change `indentscope` marker and color

If you prefer to disable git statuses.

```lua
{
  views = {
    explorer = {
      indentscope = {
        enabled = true,
        marker = ''
        group = "FylerFSDirectory"
      }
    }
  }
}
```

> [!NOTE]
>
> - Try to use only single character for `marker`.
> - `group` can be any valid highlight group.
