Fyler.nvim maintained in two core branches `main` and `stable`. `main` branch contains latest available features
and `stable` branch contains most tested and reliable code so far. Which means `main` branch could have
potential bugs(but chances are pretty low), on the other hand `stable` branch have a little old but
negligible amount of bugs, Ultimately `stable` branch recommended.

### Stable version - [lazy.nvim](https://github.com/folke/lazy.nvim)

```lua
-- Basic installation without icons
{
  "A7Lavinraj/fyler.nvim",
  dependencies = { "nvim-mini/mini.icons" },
  branch = "stable",
  lazy = false,
  opts = {
    integrations = {
      icon = "none",
    }
  },
  keys = {
    { "<leader>e", "<Cmd>Fyler<Cr>", desc = "Open Fyler View" },
  }
}

-- Basic installation with mini.icons
{
  "A7Lavinraj/fyler.nvim",
  dependencies = { "nvim-mini/mini.icons" },
  branch = "stable",
  lazy = false,
  opts = {},
  keys = {
    { "<leader>e", "<Cmd>Fyler<Cr>", desc = "Open Fyler View" },
  }
}

-- Basic installation with nvim-web-devicons
{
  "A7Lavinraj/fyler.nvim",
  dependencies = { "nvim-tree/nvim-web-devicons" },
  branch = "stable",
  lazy = false,
  opts = {
    integrations = {
      icon = "nvim_web_devicons",
    }
  },
  keys = {
    { "<leader>e", "<Cmd>Fyler<Cr>", desc = "Open Fyler View" },
  }
}
```

### Stable version - [mini.deps](https://github.com/nvim-mini/mini.deps)

```lua
-- Basic installation without icons
add({
  source = "A7Lavinraj/fyler.nvim",
  checkout = "stable",
})

require("fyler").setup({
  integrations = {
    icon = "none"
  }
})

-- Basic installation with mini.icons
add({
  source = "A7Lavinraj/fyler.nvim",
  depends = { "mini-nvim/mini.icons" },
  checkout = "stable",
})

require("fyler").setup({})

-- Basic installation with nvim-web-devicons
add({
  source = "A7Lavinraj/fyler.nvim",
  depends = { "nvim-tree/nvim-web-devicons" },
  checkout = "stable",
})

require("fyler").setup({
  integrations = {
    icon = "nvim_web_devicons"
  }
})
```

### Latest version - [lazy.nvim](https://github.com/folke/lazy.nvim)

```lua
-- Basic installation without icons
{
  "A7Lavinraj/fyler.nvim",
  dependencies = { "nvim-mini/mini.icons" },
  lazy = false,
  opts = {
    integrations = {
      icon = "none",
    }
  },
  keys = {
    { "<leader>e", "<Cmd>Fyler<Cr>", desc = "Open Fyler View" },
  }
}

-- Basic installation with mini.icons
{
  "A7Lavinraj/fyler.nvim",
  dependencies = { "nvim-mini/mini.icons" },
  lazy = false,
  opts = {},
  keys = {
    { "<leader>e", "<Cmd>Fyler<Cr>", desc = "Open Fyler View" },
  }
}

-- Basic installation with nvim-web-devicons
{
  "A7Lavinraj/fyler.nvim",
  dependencies = { "nvim-tree/nvim-web-devicons" },
  lazy = false,
  opts = {
    integrations = {
      icon = "nvim_web_devicons",
    }
  },
  keys = {
    { "<leader>e", "<Cmd>Fyler<Cr>", desc = "Open Fyler View" },
  }
}
```

### Latest version - [mini.deps](https://github.com/nvim-mini/mini.deps)

```lua
-- Basic installation without icons
add({ source = "A7Lavinraj/fyler.nvim" })

require("fyler").setup({
  integrations = {
    icon = "none"
  }
})

-- Basic installation with mini.icons
add({
  source = "A7Lavinraj/fyler.nvim",
  depends = { "mini-nvim/mini.icons" },
})

require("fyler").setup({})

-- Basic installation with nvim-web-devicons
add({
  source = "A7Lavinraj/fyler.nvim",
  depends = { "nvim-tree/nvim-web-devicons" },
})

require("fyler").setup({
  integrations = {
    icon = "nvim_web_devicons"
  }
})
```