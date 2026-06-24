## `config`

| Name                           | Default     | Possible Values                                                                             |
| ------------------------------ | ----------- | ------------------------------------------------------------------------------------------- |
| `auto_confirm_simple_mutation` | `false`     | `boolean` — skip confirm for ≤1 copy, ≤1 move, ≤1 delete, ≤5 creates                        |
| `bound_cursor`                 | `true`      | `boolean` — restrict cursor from moving outside editable region                             |
| `buf_opts`                     | `{}`        | `table<string, any>` — passed to `nvim_set_option_value`                                    |
| `extensions`                   | `{}`        | `string[]` — `'git'`, `'trash'`, `'watcher'` (see [`config.extensions`](#configextensions)) |
| `follow_current_file`          | `true`      | `boolean` — auto-follow the active file in the finder                                       |
| `hooks`                        | `{}`        | See [`config.hooks`](#confighooks)                                                          |
| `integrations`                 | `{}`        | See [`config.integrations`](#configintegrations)                                            |
| `kind`                         | `'replace'` | `string` — see [`kind`](#kind)                                                              |
| `kind_presets`                 | `{...}`     | `table<string, …>` — see [`config.kind_presets`](#configkind_presets)                       |
| `mappings`                     | `{...}`     | See [`config.mappings.*`](#configmappings)                                                  |
| `ui`                           | `{...}`     | See [`config.ui`](#configui)                                                                |
| `use_as_default_explorer`      | `true`      | `boolean` — replace Netrw as default file explorer                                          |
| `win_opts`                     | `{}`        | `table<string, any>` — passed to `nvim_set_option_value`                                    |

### `kind`

| Value                | Description                       |
| -------------------- | --------------------------------- |
| `'floating'`         | Centered floating window          |
| `'replace'`          | Replaces the current window       |
| `'split_above'`      | Split above the current window    |
| `'split_above_all'`  | Split above all windows           |
| `'split_below'`      | Split below the current window    |
| `'split_below_all'`  | Split below all windows           |
| `'split_left'`       | Split left of the current window  |
| `'split_left_most'`  | Split left of all windows         |
| `'split_right'`      | Split right of the current window |
| `'split_right_most'` | Split right of all windows        |

## `config.hooks`

| Name           | Default               | Possible Values                                                                    |
| -------------- | --------------------- | ---------------------------------------------------------------------------------- |
| `on_delete`    | deletes Neovim buffer | `fun(path: string)` — called after file deletion                                   |
| `on_highlight` | —                     | `fun(highlights: table, palette: table)` — customize highlights before they're set |
| `on_rename`    | renames Neovim buffer | `fun(old_path: string, new_path: string)` — called after file rename               |

## `config.integrations`

| Name   | Default | Possible Values                                                 |
| ------ | ------- | --------------------------------------------------------------- |
| `icon` | —       | One of: `'mini_icons'`, `'nvim_web_devicons'`, `'vim_nerdfont'` |

## `config.ui`

| Name            | Default | Possible Values                                       |
| --------------- | ------- | ----------------------------------------------------- |
| `hidden_items`  | `{...}` | See [`config.ui.hidden_items`](#configuihidden_items) |
| `indent_guides` | `false` | `boolean` — draw indent guides at each depth level    |

### `config.ui.hidden_items`

| Name             | Default        | Possible Values                                                              |
| ---------------- | -------------- | ---------------------------------------------------------------------------- |
| `switches`       | `{'dotfiles'}` | `string[]` — pre-defined toggles. `'dotfiles'` hides files starting with `.` |
| `patterns`       | `{}`           | `string[]` — toggleable Lua patterns matched against full path               |
| `always_visible` | `{}`           | `string[]` — Lua patterns always shown even if normally hidden               |
| `always_hidden`  | `{}`           | `string[]` — Lua patterns always hidden even if normally visible             |

## `config.kind_presets`

Keys are any [`kind`](#kind) value.

### Layout fields (inherited by all presets)

| Name     | Default | Possible Values                                                      |
| -------- | ------- | -------------------------------------------------------------------- |
| `col`    | —       | `integer` or [`alignment`](#alignment) — horizontal position         |
| `height` | —       | `integer` (absolute) or `string` with `'%'` (relative, e.g. `'80%'`) |
| `row`    | —       | `integer` or [`alignment`](#alignment) — vertical position           |
| `width`  | —       | `integer` (absolute) or `string` with `'%'` (relative, e.g. `'60%'`) |

### `alignment`

| Value      | Description                   |
| ---------- | ----------------------------- |
| `'start'`  | Align to start (top / left)   |
| `'center'` | Center align                  |
| `'end'`    | Align to end (bottom / right) |

## `config.mappings.*`

Keymap entry structure. Organized as `mappings.<mode>.<key> = { ... }`.

| Name       | Default | Possible Values                                                                       |
| ---------- | ------- | ------------------------------------------------------------------------------------- |
| `action`   | —       | `string` (built-in action name) or `fun(self: Finder, args: table)` — custom function |
| `args`     | —       | `table` — arguments passed to the action                                              |
| `disabled` | —       | `boolean` — set `true` to disable a default mapping                                   |
| `opts`     | —       | `table` — additional options for `vim.keymap.set`                                     |

### Default Mappings

| Mode | Key     | Action      | Args                                 |
| ---- | ------- | ----------- | ------------------------------------ |
| `n`  | `-`     | `visit`     | `{ parent = true }`                  |
| `n`  | `.`     | `visit`     | `{ cursor = true }`                  |
| `n`  | `<BS>`  | `shrink`    | `{ parent = true }`                  |
| `n`  | `<C-R>` | `refresh`   | `{ recursive = true, force = true }` |
| `n`  | `<C-S>` | `select`    | `{ split = true }`                   |
| `n`  | `<C-T>` | `select`    | `{ tabedit = true }`                 |
| `n`  | `<C-V>` | `select`    | `{ vsplit = true }`                  |
| `n`  | `<CR>`  | `select`    | —                                    |
| `n`  | `=`     | `visit`     | —                                    |
| `n`  | `g.`    | `toggle_ui` | `{ 'hidden_items' }`                 |
| `n`  | `gi`    | `toggle_ui` | `{ 'indent_guides' }`                |
| `n`  | `q`     | `close`     | —                                    |

## `config.extensions`

Each extension is enabled by including its name in the `extensions` array (e.g. `extensions = { 'git', 'trash', 'watcher' }`). Its config fields are then set under `config.extensions.<name>`.

### `config.extensions.git`

| Name      | Default | Possible Values                                                                                   |
| --------- | ------- | ------------------------------------------------------------------------------------------------- |
| `enabled` | `true`  | `boolean` — enable git status display                                                             |
| `icons`   | `{...}` | `table<string, { icon: string, hl: string }>` — maps git status codes to icon and highlight group |
| `inline`  | `true`  | `boolean` — show icons inline vs. right-aligned in the gutter                                     |

### `config.extensions.trash`

| Name      | Default | Possible Values                                                                       |
| --------- | ------- | ------------------------------------------------------------------------------------- |
| `enabled` | `false` | `boolean` — must be `true` to send deleted files to trash instead of permanent delete |

### `config.extensions.watcher`

| Name              | Default | Possible Values                                            |
| ----------------- | ------- | ---------------------------------------------------------- |
| `enabled`         | `true`  | `boolean` — enable filesystem watching for auto-refresh    |
| `debounce_ms`     | `200`   | `integer` — debounce interval in milliseconds              |
| `known_git_roots` | `{}`    | `table<string, boolean>` — auto-populated by git extension |