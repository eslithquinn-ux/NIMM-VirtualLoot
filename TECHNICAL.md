# Technical notes

The full configuration and how the optional addons work together with the Virtual Pasture.
For normal use, the [README](README.md) is enough.

## Configuration

The mod generates `config/PastureLoot.json` with these defaults.

```json
{
  "tick_per_minute": 1200,
  "drop_chance_per_minute": 0.05,
  "item_blacklist": [
    "minecraft:porkchop",
    "minecraft:beef",
    "minecraft:chicken",
    "minecraft:mutton",
    "minecraft:rabbit",
    "minecraft:fish",
    "minecraft:cooked_porkchop",
    "minecraft:cooked_beef",
    "minecraft:cooked_chicken",
    "minecraft:cooked_mutton",
    "minecraft:cooked_rabbit",
    "minecraft:cooked_fish",
    "minecraft:leather",
    "minecraft:bone",
    "minecraft:spider_eye",
    "minecraft:rotten_flesh",
    "minecraft:rabbit_hide",
    "minecraft:rabbit_foot",
    "minecraft:cod",
    "minecraft:pufferfish",
    "minecraft:bone_block",
    "minecraft:bone_meal",
    "cobblemon:sharp_beak",
    "minecraft:honey_bottle",
    "minecraft:salmon",
    "minecraft:white_wool"
  ],
  "flatten_item_quantity": false
}
```

`tick_per_minute` controls how many game ticks the mod treats as one loot minute. The default value, `1200`, is the same as 60 seconds in normal Minecraft timing.

`drop_chance_per_minute` controls the chance for each assigned Pokémon to generate loot during that configured minute. The default value, `0.05`, means each Pokémon has a 5% chance per configured minute. Internally, this is converted into a per-tick chance, so generation stays smooth instead of happening all at once.

`item_blacklist` blocks specific item IDs from being generated. If a Pokémon's rolled drop is in this list, that drop is ignored.

`flatten_item_quantity` controls stack size behavior. When disabled, generated items keep the quantity rolled by the Pokémon's drop data. When enabled, every valid generated item stack is forced to 1 item.

## Optional Compatibility

**Cobblemon Virtual Loot** works on its own with Cobblemon, but it also includes optional compatibility with other Cobblemon addons. These addons are not required. If they are not installed, the mod will keep loading normally and the extra compatibility features will simply stay disabled.

### Cobbreeding

When **Cobbreeding** is installed, Pokémon inside the Virtual Pasture can generate eggs using Cobbreeding's own breeding systems.

The compatibility respects Cobbreeding's rules, configs, timers, toggles, egg generation, inheritance, shiny chances, egg moves, egg item data, and related behavior. Eggs are inserted into the same Virtual Pasture inventory as the normal loot, without spawning Pokémon entities in the world.

The Cobbreeding button can still be used to enable or disable breeding. A stick button is also added beside it, allowing players to toggle Virtual Loot generation separately. This means a Virtual Pasture can be set to generate only loot, only eggs, both, or neither.

### Cobbleworkers

When **Cobbleworkers** is installed, the Virtual Pasture can generate loot for selected Cobbleworkers jobs without spawning the Pokémon in the world.

Supported jobs:

- `cobbleworkers:pickup_looter`
- `cobbleworkers:fishing_looter`
- `cobbleworkers:dive_looter`
- `cobbleworkers:archaeologist`

`pickup_looter` works directly from eligible Pokémon. `fishing_looter` and `dive_looter` require at least one water block with air above it within 5 blocks of the Virtual Pasture. `archaeologist` requires at least one valid archaeology block with air above it within 5 blocks of the Virtual Pasture.

All generated Cobbleworkers loot goes into the same 27-slot Virtual Pasture inventory and follows the Virtual Loot toggle.
