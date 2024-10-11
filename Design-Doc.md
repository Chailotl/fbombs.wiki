### Sources of inspiration

- [Too Much TNT](https://www.minecraftforum.net/forums/mapping-and-modding-java-edition/minecraft-mods/1282366-too-much-tnt-mod-50-tnts)
- [More Explosives](https://www.minecraftforum.net/forums/mapping-and-modding-java-edition/minecraft-mods/1279552-smp-more-explosives-mod-over-1-500-000-downloads)
- [Garry's Bombs](https://steamcommunity.com/sharedfiles/filedetails/?id=2179399512)
- [HBM's Nuclear Tech](https://nucleartech.wiki/)

### Idea checklist

- [ ] Nuke
  - Large explosion radius
  - Mushroom cloud vfx with particles
  - Realistic sound travel would be neat but not necessary
- [ ] Splitable TNT
  - tnt block is shearable and explode smaller based on left-over splits (interaction similar to cake block)
  - sheared tnt block returns small throwable, bouncing dynamite stick item
- [ ] Cat-splosion
  - Silly take on the Dwarf Fortress cat-splosions, featuring a cluster of explosive cat mobs
- [ ] Air raid siren
  - Activated by redstone
  - Plays a server-wide sound, or at least very long range with falloff
  - Thunderbolt 1000T Siren sound variants
- [ ] Radiation system for nuclear explosives
  - intensity for each pos stored in PersistentState (e.g. `HashMap<BlockPos, Integer>`)
  - [ ] flora (and fauna) slowly dies off in radiation
    - grass blocks get replaced with coarse / rooted dirt and flowers, ferns, etc. get removed or replaced with dead bush
    - leaves (and logs) either switch to dead variants (desaturated) or get removed slowly
    - LivingEntities get higher damage from ticks for greater intensity
    - a long-lasting status effect called radiation poisoning?
  - radiation blocking blocks (radiation gets placed originating from the explosion source and slowly spreads if not blocked)
  - Hazmat suit as an armour set
  - Giger Counter item
  - [ ] contaminated material 
    - BlockItems from Blocks which came from a radiation zone apply radiation poisoning effect if not carried with hazmat suit (blocks with inventories apply it to all their content if extracted) 
    - contaminated BlockItems emit a small radiation zone when placed again
- [ ] ACME content
  - Typical TNT with placable gunpowder and a special lever. When pushed the ignition slowly travels to the TNT but then the lever explodes
  - Explosive Trident, but when equipped with loyalty enchant, also damages the user on comeback 