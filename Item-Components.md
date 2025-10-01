# Components

Below are examples of code of how these components can be defined within a YAML configuration file.

## Type

Set the item type.

Configuration:
```yaml
# See https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html.
type: "DIAMOND"
```

## Display name

Add a display name to the item.

Version: `all`

Constructor: `DisplayName(String)`

Configuration:
```yaml
display-name: "&6Display name"
```

> This property supports colors (codes prefixed by the '&' symbol, hexadecimal codes) and placeholders.

## Lore

Add a lore to the item.

Version: `all`

Constructors: `Lore(List<String>)`, `Lore(String[])`

Configuration:
```yaml
# This property supports colors (color codes, hex) and placeholders.
lore:
  - "line 1"
  - "line 2"
  - "line 3"
```

> This property supports colors (codes prefixed by the '&' symbol, hexadecimal codes) and placeholders.

## Custom Model Data

Add a custom model data to the item.

Version: `all`

Constructor: `CustomModelData(int)`

Configuration:
```yaml
custom-model-data: <number>
```

## Amount

Set the amount of items.

Version: `all`

Constructor: `Amount(int)`

Configuration:
```yaml
amount: <number>
```

## Damage / Durability

Add damages to the item.

Version: `all`

Constructor: `Damage(int)`

Configuration:
```yaml
damage: <number>
```

## Glowing

Add a glowing effect to the item.

Version: `< 1.21`

Constructor: `Glow()`

Configuration:
```yaml
glow: <true|false>
```

## Glint

Toggle the glint effect on the item.

Version: `>= 1.21`

Constructor: `Glint(boolean)`

Configuration:
```yaml
glint: <true|false>
```

## Hide Tooltip

Hide the item tooltip.

Version: `>= 1.21`

Constructor: `HideTooltip()`

Configuration:
```yaml
hide-tooltip: <true|false>
```

## Tooltip Style

Add a custom tooltip style to the item.

Version: `>= 1.21`

Constructor: `TooltipStyle(NamespacedKey)`

Configuration:
```yaml
tooltip-style: "namespace:key"
```

## Item Model

Add a custom model to the item.

Version: `>= 1.21`

Constructor: `ItemModel(NamespacedKey)`

Configuration:
```yaml
item-model: "namespace:key"
```

