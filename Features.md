# Enabling/Disabling the plugin on specific slots:

It is possible to disable armor, the off-hand or main-hand.
<br>
<br>

# Roman Numerals:

All the effects that are applied to an item are shown in the item's lore.  
If you don't like numbers (1-255) you can activate the roman numerals (I-XV).
More info: [config.yml](https://github.com/hexle-at/ItemEffects/wiki/config)
<br>
<br>

# Store items: (v1.0.8-2)

This feature was added in the version v1.0.8-2<br>
You are able to store custom items and load them via a command to any player:<br>
`/itemeffects store [NAME]`<br>
`/itemeffects load [NAME] [PLAYER]`<br>
This is very useful if you have a shop plugin and want to sell prepared items.<br>
Nearly all shop plugins are able to execute a command when something is bought.
<br>
<br>

# Hiding Effects: (v1.0.9)

Fore more details check the commands!<br>
Hiding effects allows you to hide the effect from the lore.<br>
This feature was added in the version v1.0.9<br>
<br>
<br>

# Item-Effecter: (v1.0.9-2)

Usage: /itemeffecter
You can now add effect to an item via GUI.
Just put an item and a potion into the inventory and enjoy it! Also working in survival mode.
1.8 is currently NOT supported, vote on our DC: [Hexle Discord](https://dc.hexle.at)
<br>
![ItemEffecter](https://hexle.at/development/hexle/wikiimages/ItemEffecter.png)
<br>
<br>

# Plugin Metrics - bstats.org: (v1.0.9)

With the version v1.0.9 we have included the api from bstats.org.<br>
This allows us to get some stats from our plugin.<br>
We appreciate it if you do not disable bstats! Thanks!<br>

# ItemEffecter - Armor: (v1.1.0)

You can edit and create armor with effects via a gui. <br>
/itemeffecter armor<br>

# Transfer Effects: (v1.1.0)

You can transfer specified effects to a player or an entity you have hit.<br>
You need a permission to transfer effects to a player and/or an entity.<br>
/itemeffects transfer<br>

# Effect Permissions: (v1.1.0)

You can add permissions to an item, so the effects will be applied when the user has the respective permission.<br>
Up to 10 permissions can be added, if the player has ANY of the specified permissions.<br>
/itemeffects permission<br>

# Item Rename: (v1.1.0)

Edit the display name of an item: colorcodes, phrases and style are supported<br>
/itemeffects rename<br>

# Snow Trail: (v1.2.0)

Create a snow path behind a player:<br>
Command: `/itemeffects activateSnowTrail`<br>
You can then use the store/load function, to give the items to the players on your server!<br>

# Executable Commands: (v1.2.0 SPECIFIC SERVERS ONLY)

Run commands on specific events - spawn entities, particles and lot of other things!<br>
More info: [Executable Commands](https://github.com/hexle-at/ItemEffects/wiki/EXE_Commands)<br>
/itemeffecter cmd<br>

# Disable Storage Messages: (v1.2.2)

You can disable some messages from the storage system via the config => storeSystemMessages: false

# Beautiful Potion Time Durations: (v1.2.6)

You can enable beautiful time durations for the effects, it required a little bit more server resources => useBeautifulTimeDurations: true

# WorldGuard Region Extension: (v1.2.7)

Transfer effects can now be disabled when a player is in a non pvp region defined by WorldGuard.