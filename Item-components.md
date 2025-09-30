## Available components

The table below provides a summary of all the currently available item components.

| **Component**       | **Constructors**                       | Version | Comment                              |
|---------------------|----------------------------------------|---------|--------------------------------------|
| Display Name        | `DisplayName(String)`                  | all     | Support for colors and placeholders. |
| Lore                | `Lore(List<String>)`, `Lore(String[])` | all     | Support for colors and placeholders. |
| Custom Model Data   | `CustomModelData(int)`                 | all     | -                                    |
| Amount              | `Amount(int)`                          | all     | -                                    |
| Damage / Durability | `Damage(int)`                          | all     | -                                    |
| Glowing             | `Glow()`                               | < 1.21  | Add a glowing effect to the item.    |
| Glint               | `Glint(boolean)`                       | >= 1.21 | Toggle the glint effect on the item. |
| Hide Tooltip        | `HideTooltip()`                        | >= 1.21 | -                                    |
| Tooltip Style       | `TooltipStyle(NamespacedKey)`          | >= 1.21 | -                                    |
| Item Model          | `ItemModel(NamespacedKey)`             | >= 1.21 | -                                    |

## Configuration

Below are examples of code of how these components can be defined within a YAML configuration file.

### Type

```yaml
# See https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html.
type: "DIAMOND"
```

### Display name

```yaml
# This property supports colors (color codes, hex) and placeholders.
display-name: "&6Display name"
```

### Lore

```yaml
# This property supports colors (color codes, hex) and placeholders.
lore:
  - "line 1"
  - "line 2"
  - "line 3"
```

### Custom Model Data

```yaml
custom-model-data: <number>
```

### Amount

```yaml
amount: <number>
```

### Damage / Durability

```yaml
damage: <number>
```

### Glowing

```yaml
glow: <true|false>
```

### Glint

```yaml
glint: <true|false>
```

### Hide Tooltip

```yaml
hide-tooltip: <true|false>
```

### Tooltip Style

```yaml
tooltip-style: "namespace:key"
```

### Item Model

```yaml
item-model: "namespace:key"
```