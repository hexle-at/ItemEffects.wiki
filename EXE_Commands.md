# How to use the executable commands feature?

Here you find a detailed description about the feature that was added in v1.2.0!
<br>
<br>

## General information:
You can add as many cmd-references as you want to the config. <br>
It is also possible to add as many commands to a cmd-reference as you want. <br>
Each item can have multiple cmd-references and for each cmd-reference its own events can activated.
<br>
<br>

## Register a simple command:
1. Open config.yml
2. Go to the "commands" section at the bottom
3. Define a "command-reference"
> Command-reference examples: `cmd1, cmd2, cmd_hi`<br>
> You can name them as you want! <br>
> Whitespaces ARE NOT ALLOWED !! (YML Formatting) <br>
> ![Command Reference](https://hexle.at/development/hexle/wikiimages/ie_cmd1.png)
4. Add one or mmultiple command/s to the new cmd-reference
> The commands are formatted as a YML String List<br>
> Multiple commands are executed one by one - so the one at the top will be executed first<br>
5. Currently nothing will happen, you have to apply the cmd-reference onto an item
<br>
<br>


## Apply a referenced command onto an item:
1. Reload the config: `/itemeffects reload` <br>
> INFO: If you have removed a referenced-command from the config which is still applied to an item, the unavailable part will be skipped
2. `/itemeffeter cmd REFERENCED-CMD COOLDOWN REGEX`
> Woah! That looks difficult -> yeah it looks difficult but it is very easy: <br>
> `REFERENCED-CMD` is the name which you have written in the config.yml in this example "cmd1", "cmd2" or "cmd_hi" <br>
> `COOLDOWN` is a number 1-999999 - it defines the cooldown from the referenced-cmd in seconds <br>
> `REGEX` this is a mix or characters, so the plugin does know on which events the commands should be triggered - More info below <br>
> Just don't enter any cooldown or (0) and no regex to remove it from this item <br>
3. Your item with executable commands is finished
> You can spawn entities, run reward events, and much more!
<br>
<br>


## REGEX
The plugins gets the information from the cmd-regex for which events it should be triggered.

For example the regex looks like this `BACGI` or like this `BNACLDGEI` (the order is not relevant)
Here you see a list of all available events: 

>LEFT_CLICK_AIR("A"),<br>
>LEFT_CLICK_BLOCK("B"),<br>
>RIGHT_CLICK_AIR("C"),<br>
>RIGHT_CLICK_BLOCK("D"),<br>
>DROP("E"),<br>
>PICKUP("F"),<br>
>CONSUME("G"), (Eating)<br> 
>HIT("H"),<br>
>DAMAGE("I"),<br>
>DEATH("J"),<br>
>HOLDING_OFFHAND("K"), (not in 1.8)<br>
>HOLDING_MAINHAND("L"),<br>
>WEARING_ARMOR("M"),<br>
>IN_INVENTORY("N"),<br>
>ITEM_BREAK("O"),<br>
>BLOCK_BREAK("P"),<br>
>BLOCK_PLACE("Q"),<br>
>PROJECTILE_HIT("R"), (not in 1.8,1.9,1.10)<br>
>BOW_SHOOT("S"); (not in 1.8,1.9,1.10)<br>

> Probably you don't want to use this list - so just leave the regex parameter in the command empty and look what is happening! <br>
> In the inventory which is now open you can select the events which you would like to use for this command on the item. <br>
> You may use a command to create the item automatically: `/itemeffeter cmd cmd1 0 QPFGE`