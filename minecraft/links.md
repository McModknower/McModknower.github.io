Modded Minecraft Link Collection
================================

## My Sites
- [Modded Minecraft Crash Database](crash-database): Collection of exceptions and causes. If you have a crash, go here.
- [Modded Minecraft Usual Suspects](usual-suspects): Mods known for incompatibilites, performance problems, etc.
- [Modded Minecraft Self Help Guide](selfhelp): WIP site for helping yourself with a modded minecraft problem
- [McModknower's Ram Recommendation](ram): What to set your RAM allocation to / how to figure out what to set it to.

## Examples
- [tlom-1.21.1.zip](tlom-1.21.1.zip): An example datapack with a pack.mcmeta and an .mcfunction file running every tick.
- [enivonmantal\_stripped\_pine\_tags\_1.20.1.zip](enivonmantal_stripped_pine_tags_1.20.1.zip): An example datapack with some item tags.

## Performance Mods
There are some lists out there:

- https://github.com/Polytetrafluoroethylene-PTFE/MC-Optimization-Guide/tree/main/mods-n-stuff <-- looks like its regularly updated
- https://modpack-dev-knowledgebase.github.io/modpack-dev-wiki/wiki/useful-mods/ <-- last update 3 months ago
- https://github.com/TheUsefulLists/UsefulMods/tree/main/Performance <-- last updated 2025-12-08
- https://superstormer.github.io/useful-mods/ <-- last updated 2024-06-23, but here you can select for client/server only mods, not well updated (according to its author @h.mmm on 2026-12-03 on discord)

## Performance Measuring
- https://spark.lucko.me General performance measuring mod, good web viewer, great start if you have a problem
- https://observable.tas.sh Profile (Block) Entities, aggregate by type or chunk. Good for finding entities or places with entity buildups.
- https://misode.github.io/report Website for viewing vanilla profiling reports. Good if you are looking which datapack is causing lags via commands, as Spark does not show this info.
- [Modernfix](https://modrinth.com/mod/modernfix) can profile game launches when spark is also installed, see https://github.com/embeddedt/ModernFix/wiki/Profiling-game-launches on how to enable this feature.

## Bug Fixing Mods
There are a bunch of (general) bugfixing mods listed on <https://superstormer.github.io/useful-mods/>, you just have to change "Performance" to "Bug Fix" in the field at the top.
Here are mods made to fix specific bugs, which you should only install when you actually need them.

- [Long NBT Killer](https://modrinth.com/mod/long-nbt-killer) ([on CuseForge](https://www.curseforge.com/minecraft/mc-mods/long-nbt-killer))
  for when you have NBT tags nested to a depth of 512 or more.
- [Nerunia](https://modrinth.com/mod/neruina) ([on CurseForge](https://www.curseforge.com/minecraft/mc-mods/neruina))
  for when some entity or block entity is breaking your world.
- [Create: Fixed](https://www.curseforge.com/minecraft/mc-mods/create-fixed) fixes some bugs on 1.20.1 create,
  including `java.lang.IllegalStateException: Item: galosphere:silver_ingot does not exist`
- [Feature Recycler](https://modrinth.com/mod/feature-recycler)
  fixes `java.lang.IllegalStateException: Feature order cycle found, involved sources:` for 1.20.1 and 1.21.1.
- [Cyanide](https://modrinth.com/mod/cyanide) improves the error messages for errors in the world generation part of datapacks.
- [Unresolved Mod Fixes](https://www.curseforge.com/minecraft/mc-mods/unresolved-mod-fixes)
  fixes a bunch of different things, like `java.lang.IllegalStateException: Adding duplicate value 'RecordCodec[UnitDecoder[com.gametechbc.traveloptics.loot.KeyLootModifier`. See its description for more info.

## Discord Invite Links
- Modded Minecraft Discord: https://discord.gg/moddedmc  
  Description from the discord server: This is a place to discuss all things modded Minecraft from specific mods to epic modpacks and everything in-between.  
  My summary: Talk about playing modded minecraft, making packs, get help with playing modded, making your own mods, making your own packs, or making datapacks.  
- Mod Dev Zone: http://discord.moddev.zone/  
  Description from the discord server: A modding community based around the game Minecraft with a splash of other things here and there! Welcome to those who love to mod games, program and just generally have fun!  
  My summary: Making mods, Commissioning Modders/Artists, Channels for some Mods/modders, get help with making mods or crashes in your own modpack  
