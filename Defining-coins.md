## Definition

This page is about the `coins` section in the config.yml. Coins are defined and given a name. The first thing we do to define a coin, is giving it a name. Let's say we call our coin `Bronze`, it would be done like so:
```yml
coins:
  Bronze:
    # here go the parameters mentioned below
```

## Available parameters
Now under that, you can add the following parameters:

| Name | Type | Default _(when not given)_ | Description |
|-|-|-|-|
| `item: ` | `String` (to [`Material`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)) | `"GOLD_NUGGET"` | Sets the material of the coin. |
| `data: ` | `Integer` | `0` | Set the custom model data of the coin for custom textures. |
| `glow: ` | `Boolean` | `false` | Adds an enchanted effect to the coin. |
| `sound: ` | `String` (to [`Sound`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)) | `"ITEM_ARMOR_EQUIP_GOLD"` | The sound to play when coins is picked up. |
| `pitch: ` | `Float` | `0.5` | The pitch the sound plays at when picked up. |
| `value: ` | `List<Double>` | `[1.0, 1.0]` | The value of the coin will be random between those two number. |
| `stack: ` | `Boolean` | `true` | Whether the coins should stack or be loose from each other on the ground. |
| `skull: ` | `String` | `null` | Overrides `item` when set. Will use a skull with given texture. |
| `uuid: ` | `UUID` | `null` | A fixed unique ID for the coin. Can be useful for other plugins. |
| `color: ` | `String` | `6dd47e` | The color that is used for the display name in a (withdrawn) coin item. |
| `hologram: ` | `Boolean` | `false` | Show the value of a coin as a hologram above a coin on the ground. |

## Examples
Very simple coin called `Bronze` that is made from a sunflower and worth between 3 and 8 when picked up.

```yml
coins:
  Bronze:
    item: sunflower
    worth: [3.0, 8.0]
```

A coin called `Gold` that is made out of a gold ingot, doesn't stack when on the ground, has the sound of a trident hitting, when picked up, and is worth between 20 and 25.5.

```yml
coins:
  Gold:
    item: gold ingot
    worth: [20.0, 25.5]
    sound: "ITEM_TRIDENT_HIT"
    stack: false
```

Defining a coin that has a skull texture of a bag of coins, that is worth 1, and is enchanted (glowing) would be something like this.
```yml
coins:
  Bag:
    skull: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYmY3NWQxYjc4NWQxOGQ0N2IzZWE4ZjBhN2UwZmQ0YTFmYWU5ZTdkMzIzY2YzYjEzOGM4Yzc4Y2ZlMjRlZTU5In19fQ=="
    glow: true
```

### Combined
And to combine all of the examples to put in the config, it would look something like this:
```yml
coins:
  Bronze:
    item: sunflower
    worth: [3.0, 8.0]
  Gold:
    item: gold ingot
    worth: [20.0, 25.5]
    sound: "ITEM_TRIDENT_HIT"
    stack: false
  Bag:
    skull: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYmY3NWQxYjc4NWQxOGQ0N2IzZWE4ZjBhN2UwZmQ0YTFmYWU5ZTdkMzIzY2YzYjEzOGM4Yzc4Y2ZlMjRlZTU5In19fQ=="
    glow: true
```