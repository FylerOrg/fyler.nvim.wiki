# Fyler Plugin Configuration

A comprehensive guide to configuring the Fyler file explorer plugin for Neovim.

## Table of Contents

- [Basic Options](#basic-options)
  - [close_on_select](#close_on_select)
  - [confirm_simple](#confirm_simple)
  - [default_explorer](#default_explorer)
  - [track_current_buffer](#track_current_buffer)
- [Git Integration](#git-integration)
  - [git_status](#git_status)
  - [Git Status Symbols](#git-status-symbols)
- [Hooks](#hooks)
  - [on_delete](#on_delete)
  - [on_rename](#on_rename)
  - [on_highlight](#on_highlight)
- [Icons](#icons)
  - [icon](#icon)
  - [icon_provider](#icon_provider)
- [Indentation](#indentation)
  - [indentscope](#indentscope)
- [Key Mappings](#key-mappings)
  - [mappings](#mappings)
- [Popups](#popups)
- [Window Configuration](#window-configuration)
  - [win](#win)
  - [Window Border](#window-border)
  - [Window Kind](#window-kind)
  - [Window Kind Presets](#window-kind-presets)
  - [Buffer and Window Options](#buffer-and-window-options)

---

## Basic Options

### close_on_select

**Type:** `boolean`  
**Default:** `true`

Controls whether the file explorer window should automatically close when a file is selected.

- `true`: Explorer closes after file selection
- `false`: Explorer remains open after file selection

```lua
close_on_select = true
```

### confirm_simple

**Type:** `boolean`  
**Default:** `false`

Determines whether simple file operations require confirmation prompts.

- `true`: Show confirmation for simple operations
- `false`: Auto-confirm simple file operations without prompts

```lua
confirm_simple = false
```

### default_explorer

**Type:** `boolean`  
**Default:** `false`

Sets whether Fyler should replace Neovim's default netrw file explorer.

- `true`: Replace netrw as the default explorer
- `false`: Keep netrw as default, use Fyler manually

```lua
default_explorer = false
```

### track_current_buffer

**Type:** `boolean`  
**Default:** `true`

Controls whether Fyler should track and highlight the currently active buffer in the explorer.

- `true`: Highlight current buffer in explorer
- `false`: No current buffer tracking

```lua
track_current_buffer = true
```

---

## Git Integration

### git_status

**Type:** `table`

Configuration for Git integration features in the file explorer.

```lua
git_status = {
  enabled = true,
  symbols = { ... }
}
```

**enabled** (`boolean`, default: `true`)

- `true`: Enable Git status indicators
- `false`: Disable Git integration

### Git Status Symbols

**Type:** `table`

Customizable symbols for different Git file statuses:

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
on_delete = function(path)
  print("Deleted: " .. path)
end
```

### on_rename

**Type:** `function` or `nil`  
**Default:** `nil`

Function called when a file or directory is renamed or moved.

**Parameters:**

- `src_path` (string): Original path
- `dst_path` (string): New path

```lua
on_rename = function(src_path, dst_path)
  print("Renamed: " .. src_path .. " -> " .. dst_path)
end
```

### on_highlight

**Type:** `function` or `nil`  
**Default:** `nil`

Function called to customize syntax highlighting.

**Parameters:**

- `hl_groups` (table): Available highlight groups
- `palette` (table): Color palette

```lua
on_highlight = function(hl_groups, palette)
  -- Custom highlight configuration
end
```

---

## Icons

### icon

**Type:** `table`

Configuration for directory icons in the file explorer.

```lua
icon = {
  directory_collapsed = nil,
  directory_empty = nil,
  directory_expanded = nil,
}
```

**directory_collapsed** (`string` or `nil`)

- Custom icon for collapsed directories
- `nil` uses default icon

**directory_empty** (`string` or `nil`)

- Custom icon for empty directories
- `nil` uses default icon

**directory_expanded** (`string` or `nil`)

- Custom icon for expanded directories
- `nil` uses default icon

### icon_provider

**Type:** `string`  
**Default:** `"mini_icons"`

Specifies which icon provider to use for file and directory icons.

**Options:**

- `"none"`: No icons
- `"mini_icons"`: Use mini.icons plugin
- `"nvim_web_devicons"`: Use nvim-web-devicons plugin

```lua
icon_provider = "mini_icons"
```

---

## Indentation

### indentscope

**Type:** `table`

Configuration for indentation guides in the file tree.

```lua
indentscope = {
  enabled = true,
  group = "FylerIndentMarker",
  marker = "│",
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
```

---

## Popups

**Type:** `table`

Configuration for popup windows used by Fyler.

```lua
popups = {
  permission = {
    -- Popup configuration options
  }
}
```

**permission** (`table`)
Configuration for permission/confirmation popups.

**Available popup options:**

- `border`: Border style for the popup
- `height`: Popup height
- `width`: Popup width
- `left`: Left margin
- `right`: Right margin
- `top`: Top margin
- `bottom`: Bottom margin

---

## Window Configuration

### win

**Type:** `table`

Main window configuration options for the file explorer.

```lua
win = {
  border = "single",
  kind = "replace",
  kind_presets = {},
  buf_opts = {},
  win_opts = {},
}
```

### Window Border

**border** (`string`, default: `"single"`)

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

### Window Kind Presets

**kind_presets** (`table`)

Define custom window layouts with specific dimensions.

**Value formats:**

- `"(0,1]rel"`: Relative size (percentage)
- `"{1...}abs"`: Absolute size (pixels/characters)

```lua
kind_presets = {
  my_layout = {
    width = "0.3rel",
    height = "100abs"
  }
}
```

### Buffer and Window Options

**buf_opts** (`table`)
Custom buffer options applied to the explorer buffer.

**win_opts** (`table`)  
Custom window options applied to the explorer window.

```lua
buf_opts = {
  -- Buffer-specific options
  modifiable = false,
},
win_opts = {
  -- Window-specific options
  number = false,
  relativenumber = false,
}
```

---

## Example Configuration

Here's a complete example configuration with common customizations:

```lua
require("fyler").setup({
  close_on_select = false,
  default_explorer = true,

  git_status = {
    enabled = true,
    symbols = {
      Modified = "●",
      Added = "✚",
      Deleted = "✖",
      Untracked = "★",
    },
  },

  mappings = {
    ["<C-c>"] = "CloseView",
    ["<Tab>"] = "Select",
    ["s"] = "SelectVSplit",
    ["i"] = "SelectSplit",
  },

  win = {
    border = "rounded",
    kind = "split_left",
  },

  indentscope = {
    marker = "┊",
  },
})
```
