Fyler.nvim designed to be independent. It doesn't need any other plugin to work (like plenary.nvim, nui.nvim). This improves both user and developer experience but it can be extended using other plugins as integrations. Following are some configuration recipes that you might looking for.

## Icon - `config.integrations.icon`
**[mini.icons](https://github.com/nvim-mini/mini.icons)**
```lua
{ integrations = { icon = 'mini_icons' } }
```

**[nvim-web-devicons](https://github.com/nvim-tree/nvim-web-devicons)**
```lua
{ integrations = { icon = 'nvim_web_devicons' } }
```

**[vim-nerdfont](https://github.com/lambdalisue/vim-nerdfont)**
```lua
{ integrations = { icon = 'vim_nerdfont`' } }
```

## Git - `config.extensions.git`
```lua
{ extensions = { git = { enabled = true } }
-- if you want icons to be right aligned
{ extensions = { git = { enabled = true, inline = false } }
```

## Trash - `config.extensions.trash`
```lua
{ extensions = { trash = { enabled = true } }
```