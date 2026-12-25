<p align="center">
  <img src="common/src/main/resources/icon.png" alt="NIMM Virtual Loot icon" width="128">
</p>

<p align="center">
    <img src="https://i.imgur.com/e1XkYwv.png" alt="Cobblemon Virtual Loot Logo">
</p>

# Cobblemon Virtual Loot

Collect loot from your Pokémon in a **Virtual Pasture**. No Pokémon walking around and no items on the ground, so no lag from them.

`0.3.1-nimmerland` · `Minecraft 1.21.1` · `Cobblemon 1.8.4` · `NeoForge and Fabric`

## How to use it

1. Place a **Virtual Pasture** and add Pokémon, just like in a normal pasture.
2. Each Pokémon now has a 5 % chance per minute to give one of its normal drops. Fainted Pokémon give nothing.
3. **Shift + right-click** the block to take the loot out, or put a hopper underneath.

## Works with

- **Cobbreeding:** Pokémon in the Virtual Pasture can also lay eggs. Two buttons switch eggs and loot on or off separately.
- **Cobbleworkers:** Pokémon with the pickup, fishing, dive or archaeologist job bring that loot too. Fishing and diving need water within 5 blocks, archaeology needs a block to dig in.

Both are optional.

## Install

Put the `.jar` in the `mods` folder of the server **and** of every player, together with Cobblemon and Architectury API. On Fabric you also need Fabric API.

Change the settings in `config/PastureLoot.json`:

| Setting | Default | Meaning |
|---|---|---|
| `drop_chance_per_minute` | `0.05` | Chance per Pokémon and minute, `0.05` is 5 % |
| `item_blacklist` | common food and mob drops | Items that never drop |
| `flatten_item_quantity` | `false` | `true` gives only 1 item per drop |

[All settings and details](TECHNICAL.md)

## Credits and licence

The mod icon was redrawn for Nimmerland. The logo at the top and the original mod are by **Lunaz Studios**.

This is Nimmerland's version of **Cobblemon Virtual Loot** by [Lunaz Studios](https://x.com/LunazStudios), inspired by Cobblemon Pasture Loot. You may use it in modpacks and videos. Please give credit and don't claim it as your own work.

Thanks to the **Cobblemon** team, and to the creators of **Cobbreeding** and **Cobbleworkers**.

[Original licence](LICENSE.txt) · [Licence for the Nimmerland changes](NIMMERLAND-LICENSE.md)

*Cobblemon Virtual Loot is not affiliated with Cobblemon nor Minecraft. Minecraft is a trademark of Mojang Synergies AB. Cobblemon is a trademark of CobbledStudios.*
