# Welcome to fyler home page

## Table of contents

- [Configuration recipe](#configuration-recipe)

## Configuration recipe

Fyler with minimal ascii icons

```lua
{
  icon_provider = ""
}
```

Fyler with no icon

```lua
{
  icon_provider = function()
    return "", ""
  end
}
```

Fyler with custom icon logic

```lua
{
  icon_provider = function(type, name)
    if type == "directory" then
      return "D", "FylerBlue"
    elseif type == "link" then
      return "L", "FylerWhite"
    else
      return "F", "FylerWhite"
    end
  end
}
```