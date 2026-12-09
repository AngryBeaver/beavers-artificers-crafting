## 2.0.1
- Needs Beaver's Crafting 5.1.4 or newer: it tells the Gamemaster about old copies of the recipes in the world, for
  all Beaver's modules in one short dialog (before, each module asked on its own). It also finds copies without a
  record of their compendium (by name) and copies imported with Foundry 11; a long list scrolls.

## 2.0.0
- requires Beaver's Crafting 5.1.2 (was 4.18.3): the recipes are used from the compendium, nothing to import
- the recipes are stored in the shape of Beaver's Crafting 5.0 and their code uses its API (`ctx`); the setting
  "Code on the 4.x API" of Beaver's Crafting no longer lists them
- the row "Artificer: halved crafting time" of the setting Crafting hooks uses `ctx` (version 2: replaces the stored
  row; changes you made to it are replaced as well)
- Upgrading: **delete the recipes you imported into the world before**; they are the old version, and a world recipe
  with the same name replaces the compendium's, also for players who can't see it. Plans an Artificer learned
  before keep working until Beaver's Crafting 6.0: give them again to get the new version
- After an update the Gamemaster is told when the world has older copies of the compendium recipes
  and can delete them with one click; asked at every login until "Delete them" or "Keep them" is chosen.

## 1.1.0
- requires Beaver's Crafting 4.18.3 (was 4.13.0)
- **Tools of the Trade, halved crafting time**: with Beaver's Crafting 4.18.3 a row "Artificer: halved crafting time" in
  its setting Crafting hooks (on by default, the GM can switch it off or change it). An Artificer crafts the items of
  their subclass in half the days of work, rounded up: Alchemist potions, Armorer armor and shields, Artillerist wands,
  Battle Smith weapons, Cartographer spell scrolls
- recommends Beaver's Beyond Parser: if you own Eberron: Forge of the Artificer on D&D Beyond, it imports your copy (class, features, the items of the
  Artificer's own plans), which this module uses as they are; shown in Manage Modules with its reason
- the module's description links the parser (setup screen and Manage Modules), the manifest links the README
- an item of a plan is missing: the Gamemasters get a chat card (once per session) with where it comes from, a link to
  the parser and a button that copies its manifest URL

## 1.0.0
- the recipe "Tinker's Magic" (moved from Beaver's Crafting), now with its cost: one use of Tinker's Magic
- the Script "Tinker's Magic use": the feature's own uses, or a counter of this module (Intelligence modifier, back after a long rest)
- Replicate Magic Item: a recipe per plan, in folders by Artificer level (2, 6, 10, 14)
  - learn a plan by putting its recipe on the actor; removing it makes its items vanish
  - Scripts "Artificer level N" and "Replicate Magic Item" (items per long rest, each from a different plan)
  - more items than the level allows: the oldest vanishes; items that need attunement are attuned
  - +1 / +2 plans: the chosen base item gets the magic bonus
- every result is looked up when crafted: Dungeon Master's Guide / Player's Handbook first, then the SRD, then any
  compendium or world item with that name and type; none: an error says the item is not in the SRD 5.2
