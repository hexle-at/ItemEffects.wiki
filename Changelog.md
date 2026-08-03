Version 1.3.0 Versionsupport, Bugfixes
> + Minecraft 26.x support (new year-based version numbering)
> + Future Minecraft versions are now supported automatically instead of being rejected
> + Fixed version detection on 1.20.5+ (Netherite armor, gold armor and the effect GUI were broken)
> + All effects are now available (infested, oozing, weaving, wind_charged - new effects are detected automatically)
> + Minor improvements:
> > * larger effect selection GUI (6 rows)
> > * permissions are now registered correctly
> > * correct startup message instead of the contradicting "compatible / not compatible" lines
> > * removed the recentTps error on startup
> > * experimentalVersions option works again
> > * selecting effects in the GUI works again on 1.20.5+
> > * effect icons no longer cause errors on 1.9 - 1.12
> > * config upgrade no longer resets the WorldGuard, soulbound and snow settings


Version 1.2.7 Features, Versionsupport, Bugfixes
> + Added Worldguard extension for transfer effects in regions (pvp on/off)
> + 1.21 support
> + Minor improvements:
> > - event loggers
> > - bugfixes
> > - armor swap issue
> > - pick up bug
> > - infinite effect issue

Version 1.2.6 Features and Bugfixes
> + Swichting armor pieces with right click is now working
> + Darkness effect problems
> + Effects removed when the armor breaks
> + Beautiful potion effect duration -> new option in config.yml
> + Icon Visibility for 1.8.8+ and some minor bugs in 1.8.8

Version 1.2.5 Version support
> + Updated NBT-API library
> + Provided 1.20.4 support
> + Resolved bugfixes regarding 1.20.4

Version 1.2.4 Bugfix and Feature
> + Updated NBT-API library
> + Bugfix regarding effects in 1.20.2
> + Feature for survival servers: removeAllEffectsOnLeave true/false

Version 1.2.3 Bugfixes and Improvements
> + Added compatibility for 1.20.X
> + Updated the NBT-Library
> + Fixed a bug regarding itemframes
> + Added a new subcommand: /itemeffects modify POTION AMPLIFIER
> + Added the possibilty to disable the message from the storage system

Version 1.2.2 Bugfixes, Features
> + Added compatibility for 1.20
> + Updated the NBT-Library
> + Fixed a bug regarding itemframes
> + Added a new subcommand: /itemeffects modify POTION AMPLIFIER
> + Added the possibilty to disable the message from the storage system

Version 1.2.1 Bugfixes, Patches
> + Added compatibility for 1.19.3
> + Updated the NBT-Library
> + Fixed bugs regarding transfer effects
> + Some minor patches regarding the command handling

Version 1.2.0 Features, Bugfixes, Performance
> + Added a new feature which allows to create a snow path behind a player [More Info - WIKI](https://github.com/hexle-at/ItemEffects/wiki/Features#snow-trail-v120)
> + Fixed a bug regarding soulbound uses
> + Improved the NBT Handler a little bit
> + Providing a new feature which is in testing state and available for specific servers
> + More functionality for lower versions (<1.12)

Version 1.1.6 Features and Bugfixes
> + Provided a better tabcompleter - more userfriendly
> + Transfer effects are now working with bows
> + Added new effect: soulbound (keep the item when you die)
> + Added a missing compatibility with 1.19.2
> + Improved performance when checking for effects on items
> + Fixed three minor bugs
> + Fixed an exception in 1.8

Version 1.1.5 Quickfix
> + Fixed a huge bug which shut down the server
> + Updated the NBT-Library
> + Added a description in the config

Version 1.1.4 Bugfixes
> + Fixed two bugs with health boost and nausea
> + Added one more option to the config: updateEffectsOnCommand
> + Fixed an error for 1.8 when clicking in inventories
> + Fixed an error in 1.19 when moving items using hotkeys
> + Small performance improvements

Version 1.1.3 1.19 Support
> + New Effect: Darkness
> + 1.19 Support

Version 1.1.2 Bugfixes
> + Console-Error-Spam fixed
> + Subcommand error fixed
> + Chest-Effect-Cheat fixed

Version 1.1.1 Bugfixes
> + Bugfix: Effects on a pumpkin when on head will get removed now, if not worn anymore
> + Bugfix: Middle-Click on an item with effects will not apply the effect

Version 1.1.0 Features
> + ItemEffecter Amor - Edit/Customize armor easily!
> + Transfer Effects - Apply effects onto another player and/or an entity
> + Rename Items - Change the displayname
> + Effect Permissions - Only players with the permission will get the effects

Version 1.0.9-3 Permissions
> + Every command has its own permission! [WIKI](https://github.com/hexle-at/ItemEffects/wiki/Permissions)
> + Some plugin messages have changed
> -> We are currently working on multiple new features which were suggested by the community!


Version 1.0.9-2 New Feature + 1.18.2 Support
> + 1.18.2 Support
> + New Feature:
> /itemeffecter
> -> Add effects onto an item via GUI
> -> Just put an item and a potion into the inventory and enjoy it
> -> Also working in survival mode
> -> 1.8 is currently NOT supported, vote on our DC https://dc.hexle.at


Versoin 1.0.9 Features + Bugfixes
> + Bugfix: Some little bugfixes that occured on clickevents.
> + Performance: There are some improvements regarding how the effects were read and given to a player.
> + Feature:
> -> New Sub-Commands: <hide/hidden/hiddenEffects> 
> -> Hiding Effects: Effects can be hided! (NBTAPI by tr7zw [Link])
> -> Config: The config is now updating fully automatically!
> -> Metrics: We have included bstats.org to have some plugin stats.
> -> Mobs: They are now also able to get the effects. (PickUp/Drop)



Version 1.0.8-2 - Bugfix + Feature
> + Items that were swapped from the off-hand into any type of inventory were not dealt with properly.
> + New Commands: /itemeffects store/load/list/delete ...
> + Store custom items!
> -> Load these items to any player via console or a ingame command
> + You find more details in this wiki: [Features](https://github.com/hexle-at/ItemEffects/wiki/Features) [Commands](https://github.com/hexle-at/ItemEffects/wiki/Commands)


Version 1.0.8-1 - Bugfix
> + When a player opened an inventory the effect did not had the right amplifier. This is now fixed! Thanks for reporting this bug!


Version 1.0.8 - 1.18 Update
> + 1.18 Support
> + Bugfix: Now showing the correct effect strength on the item
> -> (Probably you have to set up some items again!)​
> + Added a missing effect type: invisibility
> What is planned? (v1.1.0)
> -> hiding the effects on the item (Progress: 80-90%)
> -> the itemeffecter (Progress: 40%)


Version 1.0.7
> + Bugfix: The effect was +1 -> this has been corrected
> + Roman numerals: I,II,...,VX (1-15)
> + Wiki: ItemEffects
> + some changes in the config.yml
> What's planned? (v.1.1.0)
> -> hiding the effects on the item
> -> the itemeffecter


Version 1.0.6 - Language-Update
> + When an effect is applied to the item it will be translated to the current language, which can be changed in the config.yml
> + It is possible to have multiple languages on the same item
> + The plugin does NOT translate effects, which are already applied


Version 1.0.5 - 1.17 Update
> + 1.17 support
> + bug fixes
> + Alpha-Test: /itemeffecter - not published yet


Version 1.0.4
> +Language added: turkish (tr in the config file)
> +Update-Checker problem with lower versions fixed


Version 1.0.2
> + Problem with main and off hand fixed.
> + Spigot-Updater information in console added.