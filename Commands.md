# /itemeffects ... _(v1.0.0)_
> The main command to use the plugin
***
### [] <- required; <> <- optional
* **help** - Shows the help message.
* **add [EFFECT] \<amplifier> \<hide>** - Adds the mentioned effect on the item, which you are currently holding in your hand. <br>
`[EFFECT] - A Potioneffect of minecraft.`<br>
`<amplifier> - The amplifier of the Effect (1-255).`<br>
`<hide> - If you want to hide the Effects.`<br>
* **remove [ROW_ID] \<hidden>** - Removes the effect, from the item you are currently holding. <br>
`[ROW_ID] - The line of the Effect. (Starts with 1)`<br>
`<hidden> - If the one to be removed is a hidden effect.`<br>
* **clear \<hidden>** - Removes all effects from the item. <br>
`<hidden> - Removes all hidden effects.`<br>
* **store [NAME]** - Stores an item with the given name. _(v1.0.8-2)_ <br>
`[NAME] - How you want to name the item.`<br>
* **hiddenEffects** - Shows the hidden effects of an item. _(v1.0.9)_
* **load [NAME] \<PLAYER>** - Loads an item. _(v1.0.8-2)_ <br>
`[NAME] - The name of the item, which should be loaded.`<br>
`<PLAYER> - The player who will recieve the item (empty = the sender).`<br>
* **list [PAGE]** - Lists the stored items. _(v1.0.8-2)_ <br>
`[PAGE] - The page which is shown, if there are more than 10 items.`<br>
* **delete [NAME]** - Deletes a stored item. _(v1.0.8-2)_ <br>
`[NAME] - The name of the item which should be deleted.`<br>
* **info** - Shows the plugin info + version. _(v1.0.8-2)_ <br>
* **permission** - Manage permissions of the item. _(v1.1.0)_ <br>
` add [PERMISSION] - Add a permission to the item in your hand. Only users with the permission will get the effects.`<br>
` clear - Removes all permissions from the item in your hand`<br>
` list - Shows all permissions from the item in your hand`<br>
* **transfer [EFFECT] [AMPLIFIER] [DURATION] [TIME_USE]** - Adds an effect that will be transferd when the player hits another player and/or entity.<br>
` [EFFECT] - Which Effect should it be.`<br>
` [AMPLIFIER] - Which amplifier the effect should have (1-255).`<br>
` [DURATION] - How long the enemy has the effect (in seconds).`<br>
` [TIMES_USE] - How often the effects get transferred (empty for infinite)`<br>
* **activateSnowTrail** - Enables the snowtrail effect on an item _(v1.2.0)_ <br>
* **modify [EFFECT] [AMPLIFIER]** - Modifies hidden effects - So you can edit the items more easily _(v1.2.2)_ <br>

# /itemeffecter ... _(v1.0.9-2)_
> You can add effects to an item via GUI (just run itemeffecter to apply an effect to any item)
* **help** - Shows the help message.
* **armor** - Opens the armor editor _(v1.1.0)_

**The subcommand <hide/hidden> was introduced in _v1.0.9_! - This allows to use hidden effects on any item.**
