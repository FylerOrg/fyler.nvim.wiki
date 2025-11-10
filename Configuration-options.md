# Fyler Plugin Configuration

A comprehensive guide to configuring the Fyler file explorer plugin for Neovim.

## Table of Contents

- [Configuration Structure](#configuration-structure)
- [Hooks](#hooks)
  - [on_delete](#on_delete)
  - [on_rename](#on_rename)
  - [on_highlight](#on_highlight)
- [Integrations](#integrations)
  - [icon](#icon)
- [Views](#views)
  - [Finder View](#finder-view)
- [Basic Options](#basic-options)
  - [close_on_select](#close_on_select)
  - [confirm_simple](#confirm_simple)
  - [default_explorer](#default_explorer)
  - [delete_to_trash](#delete_to_trash)
  - [follow_current_file](#follow_current_file)
- [Git Integration](#git-integration)
  - [git_status](#git_status)
  - [Git Status Symbols](#git-status-symbols)
- [Icons](#icons)
  - [Directory Icons](#directory-icons)
- [Indentation](#indentation)
  - [indentscope](#indentscope)
- [Key Mappings](#key-mappings)
  - [mappings](#mappings)
- [File System Watcher](#file-system-watcher)
  - [watcher](#watcher)
- [Window Configuration](#window-configuration)
  - [win](#win)
  - [Window Border](#window-border)
  - [Window Kind](#window-kind)
  - [Window Kinds Presets](#window-kinds-presets)
  - [Buffer and Window Options](#buffer-and-window-options)

---

## Configuration Structure

Fyler now uses a structured configuration format organized into three main sections:

```lua
require("fyler").setup({
  hooks = { ... },
  integrations = { ... },
  views = {
    finder = { ... }
  }
})
```

---

## Hooks

Fyler provides several hook functions that allow you to execute custom code during specific events.

### on_delete

**Type:** `function` or `nil`  
**Default:** `nil`

Function called when a file or directory is deleted.

**Parameters:**

- `path` (string): Path of the deleted file/directory

```lua
hooks = {
  on_delete = function(path)
    print("Deleted: " .. path)
  end
}
```

### on_rename

**Type:** `function` or `nil`  
**Default:** `nil`

Function called when a file or directory is renamed or moved.

**Parameters:**

- `src_path` (string): Original path
- `dst_path` (string): New path

```lua
hooks = {
  on_rename = function(src_path, dst_path)
    print("Renamed: " .. src_path .. " -> " .. dst_path)
  end
}
```

### on_highlight

**Type:** `function` or `nil`  
**Default:** `nil`

Function called to customize syntax highlighting.

**Parameters:**

- `hl_groups` (table): Available highlight groups
- `palette` (table): Color palette

```lua
hooks = {
  on_highlight = function(hl_groups, palette)
    -- Custom highlight configuration
  end
}
```

---

## Integrations

### icon

**Type:** `string`  
**Default:** `"mini_icons"`

Specifies which icon provider to use for file and directory icons.

**Options:**

- `"none"`: No icons
- `"mini_icons"`: Use mini.icons plugin
- `"nvim_web_devicons"`: Use nvim-web-devicons plugin

```lua
integrations = {
  icon = "mini_icons"
}
```

---

## Views

### Finder View

All file explorer settings are now organized under `views.finder`:

```lua
views = {
  finder = {
    -- All finder-specific configuration
  }
}
```

---

## Basic Options

### close_on_select

**Type:** `boolean`  
**Default:** `true`

Controls whether the file explorer window should automatically close when a file is selected.

- `true`: Explorer closes after file selection
- `false`: Explorer remains open after file selection

```lua
views = {
  finder = {
    close_on_select = true
  }
}
```

### confirm_simple

**Type:** `boolean`  
**Default:** `false`

Determines whether simple file operations require confirmation prompts.

- `true`: Show confirmation for simple operations
- `false`: Auto-confirm simple file operations without prompts

```lua
views = {
  finder = {
    confirm_simple = false
  }
}
```

### default_explorer

**Type:** `boolean`  
**Default:** `false`

Sets whether Fyler should replace Neovim's default netrw file explorer.

- `true`: Replace netrw as the default explorer
- `false`: Keep netrw as default, use Fyler manually

```lua
views = {
  finder = {
    default_explorer = false
  }
}
```

### delete_to_trash

**Type:** `boolean`  
**Default:** `false`

Controls whether deleted files and directories should be moved to the system trash instead of being permanently deleted.

- `true`: Move deleted items to system trash
- `false`: Permanently delete items

```lua
views = {
  finder = {
    delete_to_trash = false
  }
}
```

### follow_current_file

**Type:** `boolean`  
**Default:** `true`

Controls whether Fyler should track and highlight the currently active buffer in the explorer.

- `true`: Highlight current file in explorer
- `false`: No current file tracking

```lua
views = {
  finder = {
    follow_current_file = true
  }
}
```

---

## Git Integration

### git_status

**Type:** `table`

Configuration for Git integration features in the file explorer.

```lua
views = {
  finder = {
    git_status = {
      enabled = true,
      symbols = { ... }
    }
  }
}
```

**enabled** (`boolean`, default: `true`)

- `true`: Enable Git status indicators
- `false`: Disable Git integration

### Git Status Symbols

**Type:** `table`

Customizable symbols for different Git file statuses. The default symbols use ASCII characters.

| Status      | Default Symbol | Description                     |
| ----------- | -------------- | ------------------------------- |
| `Untracked` | `"?"`          | Files not tracked by Git        |
| `Added`     | `"+"`          | Files staged for commit         |
| `Modified`  | `"*"`          | Files with uncommitted changes  |
| `Deleted`   | `"x"`          | Files deleted from working tree |
| `Renamed`   | `">"`          | Files that have been renamed    |
| `Copied`    | `"~"`          | Files that have been copied     |
| `Conflict`  | `"!"`          | Files with merge conflicts      |
| `Ignored`   | `"#"`          | Files ignored by Git            |

```lua
symbols = {
  Untracked = "?",
  Added = "+",
  Modified = "*",
  Deleted = "x",
  Renamed = ">",
  Copied = "~",
  Conflict = "!",
  Ignored = "#",
}
```

You can customize these to use Nerd Font icons if preferred:

```lua
symbols = {
  Untracked = "",
  Added = "",
  Modified = "",
  Deleted = "󰍶",
  Renamed = "󰑕",
  Copied = "",
  Conflict = "",
  Ignored = "",
}
```

---

## Icons

### Directory Icons

**Type:** `table`

Configuration for directory icons in the file explorer.

```lua
views = {
  finder = {
    icon = {
      directory_collapsed = nil,
      directory_empty = nil,
      directory_expanded = nil,
    }
  }
}
```

**directory_collapsed** (`string` or `nil`)

- Custom icon for collapsed directories
- `nil` uses default icon from the configured icon provider

**directory_empty** (`string` or `nil`)

- Custom icon for empty directories
- `nil` uses default icon from the configured icon provider

**directory_expanded** (`string` or `nil`)

- Custom icon for expanded directories
- `nil` uses default icon from the configured icon provider

---

## Indentation

### indentscope

**Type:** `table`

Configuration for indentation guides in the file tree.

```lua
views = {
  finder = {
    indentscope = {
      enabled = true,
      group = "FylerIndentMarker",
      marker = "│",
    }
  }
}
```

**enabled** (`boolean`, default: `true`)

- `true`: Show indentation guides
- `false`: Hide indentation guides

**group** (`string`, default: `"FylerIndentMarker"`)

- Highlight group name for indentation markers

**marker** (`string`, default: `"│"`)

- Character used for indentation guide lines

---

## Key Mappings

### mappings

**Type:** `table`

Customizable key mappings for file explorer actions.

| Key     | Default Action | Description                     |
| ------- | -------------- | ------------------------------- |
| `q`     | `CloseView`    | Close the explorer window       |
| `<CR>`  | `Select`       | Select/open file or directory   |
| `<C-t>` | `SelectTab`    | Open file in new tab            |
| `\|`    | `SelectVSplit` | Open file in vertical split     |
| `-`     | `SelectSplit`  | Open file in horizontal split   |
| `^`     | `GotoParent`   | Navigate to parent directory    |
| `=`     | `GotoCwd`      | Go to current working directory |
| `.`     | `GotoNode`     | Focus on current node           |
| `#`     | `CollapseAll`  | Collapse all directories        |
| `<BS>`  | `CollapseNode` | Collapse current directory      |

```lua
views = {
  finder = {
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
    }
  }
}
```

---

## File System Watcher

### watcher

**Type:** `table`

Configuration for file system watching, which monitors changes to files and directories.

```lua
views = {
  finder = {
    watcher = {
      enabled = false,
    }
  }
}
```

**enabled** (`boolean`, default: `false`)

- `true`: Enable file system watching (includes automatic Git status updates)
- `false`: Disable file system watching

> **Note:** When enabled, the watcher will automatically update the explorer view when files are created, modified, or deleted, and will also refresh Git status indicators.

---

## Window Configuration

### win

**Type:** `table`

Main window configuration options for the file explorer.

```lua
views = {
  finder = {
    win = {
      border = "single",
      kind = "replace",
      kinds = {},
      buf_opts = {},
      win_opts = {},
    }
  }
}
```

### Window Border

**border** (`string`, default: `vim.o.winborder` or `"single"`)

Border style for the explorer window.

**Options:**

- `"none"`: No border
- `"single"`: Single line border
- `"double"`: Double line border
- `"rounded"`: Rounded corners
- `"solid"`: Solid border
- `"shadow"`: Border with shadow

### Window Kind

**kind** (`string`, default: `"replace"`)

Determines how the explorer window is displayed.

**Options:**

- `"float"`: Floating window
- `"replace"`: Replace current window
- `"split_above"`: Create horizontal split above current window
- `"split_above_all"`: Create horizontal split above all windows
- `"split_below"`: Create horizontal split below current window
- `"split_below_all"`: Create horizontal split below all windows
- `"split_left"`: Create vertical split to the left of current window
- `"split_left_most"`: Create vertical split at the leftmost position
- `"split_right"`: Create vertical split to the right of current window
- `"split_right_most"`: Create vertical split at the rightmost position

### Window Kinds Presets

**kinds** (`table`)

Predefined window layouts for each window kind. Each kind can have custom dimensions and positioning.

**Value formats:**

- Percentage: `"70%"` (relative to available space)
- Absolute: `"30abs"` (absolute characters/lines)

**Available kinds and their default configurations:**

```lua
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
  },
  split_below = {
    height = "70%",
  },
  split_below_all = {
    height = "70%",
  },
  split_left = {
    width = "70%",
  },
  split_left_most = {
    width = "30%",
  },
  split_right = {
    width = "30%",
  },
  split_right_most = {
    width = "30%",
  },
}
```

**Customization example:**

```lua
kinds = {
  float = {
    height = "80%",
    width = "60%",
    top = "10%",
    left = "20%",
  },
  split_left_most = {
    width = "25%",
  },
}
```

### Buffer and Window Options

**buf_opts** (`table`)

Custom buffer options applied to the explorer buffer.

**Default buffer options:**

```lua
buf_opts = {
  filetype = "fyler",
  syntax = "fyler",
  buflisted = false,
  buftype = "acwrite",
  expandtab = true,
  shiftwidth = 2,
}
```

**win_opts** (`table`)  

Custom window options applied to the explorer window.

**Default window options:**

```lua
win_opts = {
  concealcursor = "nvic",
  conceallevel = 3,
  cursorline = false,
  number = false,
  relativenumber = false,
  winhighlight = "Normal:FylerNormal",
  wrap = false,
}
```

---

## Example Configuration

Here's a complete example configuration with common customizations:

```lua
require("fyler").setup({
  -- Custom hooks
  hooks = {
    on_delete = function(path)
      print("Deleted: " .. path)
    end,
    on_rename = function(src_path, dst_path)
      print("Renamed: " .. src_path .. " -> " .. dst_path)
    end,
  },

  -- Icon integration
  integrations = {
    icon = "mini_icons",
  },

  -- Finder view configuration
  views = {
    finder = {
      -- Basic options
      close_on_select = false,
      default_explorer = true,
      delete_to_trash = true,
      follow_current_file = true,

      -- Git integration
      git_status = {
        enabled = true,
        symbols = {
          Modified = "●",
          Added = "✚",
          Deleted = "✖",
          Untracked = "★",
        },
      },

      -- Custom key mappings
      mappings = {
        ["<C-c>"] = "CloseView",
        ["<Tab>"] = "Select",
        ["s"] = "SelectVSplit",
        ["i"] = "SelectSplit",
      },

      -- File system watcher
      watcher = {
        enabled = true,
      },

      -- Indentation guides
      indentscope = {
        marker = "┊",
      },

      -- Window configuration
      win = {
        border = "rounded",
        kind = "split_left_most",
        kinds = {
          split_left_most = {
            width = "25%",
          },
          float = {
            height = "80%",
            width = "60%",
            top = "10%",
            left = "20%",
          },
        },
      },
    },
  },
})
```

## Minimal Configuration

For a minimal setup with sensible defaults:

```lua
require("fyler").setup({
  views = {
    finder = {
      default_explorer = true,
    },
  },
})
```