## Telescope extension with zoxide
```lua
local has_telescope, telescope = pcall(require, 'telescope')

if not has_telescope then error('Fyler.nvim requires telescope.nvim') end

local action_state = require('telescope.actions.state')
local actions = require('telescope.actions')
local config = require('telescope.config')
local finders = require('telescope.finders')
local fyler = require('fyler')
local pickers = require('telescope.pickers')

local default_opts = {
  sorting_strategy = 'ascending',
  layout_config = {
    horizontal = {
      prompt_position = 'top',
    },
  },
}

local finder = finders.new_async_job({
  command_generator = function() return { 'zoxide', 'query', '--list' } end,
  entry_maker = function(entry)
    if not entry or #entry == 0 then return nil end
    return {
      value = entry,
      display = entry,
      ordinal = entry,
    }
  end,
})

return telescope.register_extension({
  exports = {
    setup = function(opts) default_opts = vim.tbl_deep_extend('force', default_opts, opts) end,
    zoxide = function()
      pickers
        .new(default_opts, {
          debounce = 100,
          prompt_title = 'Fyler Zoxide',
          finder = finder,
          sorter = config.values.generic_sorter(),
          attach_mappings = function(prompt_bufnr)
            actions.select_default:replace(function()
              local selection = action_state.get_selected_entry()
              actions.close(prompt_bufnr)

              if selection then fyler.open({ root_path = selection.value }) end
            end)

            return true
          end,
        })
        :find()
    end,
  },
})
```
## MiniExtra picker with zoxide
```lua
require('mini.extra').pickers.fyler_zoxide = function(local_opts, opts)
  local_opts = local_opts or {}
  opts = opts or {}
                                                                        
  local source = vim.tbl_deep_extend('force', {
    name = 'Fyler Zoxide',
    choose = vim.schedule_wrap(function(item)
      require('fyler').open({ root_path = item })
    end),
  }, local_opts.source or {})
                                                                        
  return require('mini.pick').builtin.cli(
    { command = { 'zoxide', 'query', '--list' } },
    vim.tbl_deep_extend('force', { source = source }, opts)
  )
end
```