### The plugins config:

## version: "1.2.2"
Contains the current version from the config/plugin.
## noperm: "§4You don't have permission!"
This message will be sent when the player does not have enaugh permissions.
## prefix: "§9[§aItemEffects§9] "
This is the plugins prefix.
## lang: en
Here you can change the language. (de,en,fr,tr,ru)  
According to the set language, the effects will be translated.  
(EXISTING ITEMS WON'T BE TRANSLATED!)
## roman-numerals: false
If you want to use roman numerals. (I,II...VX) (1-15)  
(-EFFECT ~I)  
(-EFFECT ~III)  
...
## updater: true
If the UpdateChecker is enabled=true or disabled=false.
## Acivated slots:
* main-hand: true
> If the plugins checks the main-hand
* off-hand: true
> If the plugin checks the off-hand (1.9+)
* armor: true
> If the plugin checks the armor
## resethealthonchest: false
Set the extra hearts to normal health when opening a chest, some users voted for this feature.
## enable-hidden-effects: true
If hidden effects are enabled (NBT)
## enable-mobs: false
If mobs will get the effects too, when they pick up an item, with effects
## itemeffecter-item: true
If the itemeffecter is enabled
## itemeffecter-settings: "choose"
Wether the user can choose beetween hidden or visible effects or this is locked. If the itemeffecter is disabled, this has no effect.
## itemeffecter-armor: true
If the armor editor is enabled
## updateEffectsOnCommand: true
If the plugin should check the effects when a command is executed - REMOVES EFFECTS WHEN YOU HOLD AN ITEM IN YOUR MAIN HAND, WHICH ARE NOT ADDED BY THE PLUGIN
## infinityOnlyOnActiveSlots: false
If the soulbound effect is active when you have the item on an active slot (offhand, mainhand, armorslots) or in the whole inventory
## saveEntitySpawn: true
If the plugin should spawn the entity when there is air on top of the block
## snowEffectOnBootsOnly: true
If the plugin should check the boots only when creating a snow path behind the player
## removeSnowAfterSeconds: 15
How long the snow should stay on the ground in seconds; 0 or -1 to disable the despawn of the snow
## spawnSnowGolemOnDeathOnChristmas: false
If snow golems should be spawned on the 23/24/25 of December when a player dies
## storeSystemMessages: true
If the storage system should send additional messages to players or not
## removeAllEffectsOnLeave: true
If the plugin should remove all effects when a player leaves the server - you might DISABLE this for survival servers
## ignoreWorldGuardRegions: false
If WorldGuard regions should be ignored and the effects (like transfer) work everywhere.

True: only in offhand, mainhand, armorslots | False: in every slot from your inventory
## Effect-Translations:
**Order of the language: ["en", "de", "fr", "ru", "tr"]**
> CONFUSION: ["nausea","Übelkeit", "nausées", "ТОШНОТА",  "mide_bulantısı"]  
> NIGHT_VISION: ["night_vision", "Nachtsicht", "nuit_vision", "НОЧНОЕ_ЗРЕНИЕ", "gece_görüşü"]  
> SPEED: ["speed", "Geschwindigkeit", "vitesse", "СКОРОСТЬ", "hız"]  
> ABSORPTION: ["absportion", "Absorption", "absorption", "ПОГЛОЩЕНИЕ", "absorpsiyon"]  
> UNLUCK: ["bad_luck", "Pech", "malchance", "НЕВЕЗЕНИЕ", "şanssızlık"]  
> BAD_OMEN: ["bad_omen", "Böses_Omen", "mauvais_présage", "ДУРНОЕ_ЗНАМЕНИЕ", "kötü_alâmet"]  
> BLINDNESS: ["blindness", "Blindheit", "cécité", "СЛЕПОТА", "körlük"]  
> CONDUIT_POWER: ["conduit_power", "Meereskraft", "conduit_puissance", "МОРСКАЯ_СИЛА", "kanal gücü"]  
> DOLPHINS_GRACE: ["dolphins_grace", "Gunst_des_Delfins", "dolphins_de_grâce", "ГРАЦИЯ_ДЕЛЬФИНА", "yunuslar_zarafet"]  
> FIRE_RESISTANCE: ["fire_resistance", "Feuerschutz", "fire_resistance", "ОГНЕСТОЙКОСТЬ", "ateşe_karşı_direnç"]  
> GLOWING: ["glowing", "Leuchten", "brillant", "СВЕЧЕНИЕ", "parlayan"]  
> FAST_DIGGING: ["haste", "Eile", "hâte", "СПЕШКА", "acele"]  
> HEALTH_BOOST: ["health_boost", "Extraenergie", "boost_santé", "ПРИЛИВ_ЗДОРОВЬЯ", "sağlık_boost"]  
> HUNGER: ["hunger", "Hunger", "faim", "ГОЛОД", "açlık"]  
> HARM: ["instant_damage", "Direktschaden", "instant_dommages", "МОМЕНТАЛЬНЫЙ_УРОН", "anında_hasar"]  
> HEAL: ["instant_health", "Direktheilung", "santé_instantanée", "ИСЦЕЛЕНИЕ", "anında_sağlık"]  
> HERO_OF_THE_VILLAGE: ["hero_of_the_village", "Held_des_Dorfes", "héros_du_Village", "ГЕРОЙДЕРЕВНИ", "köy_kahramanı"]  
> INVISIBILITY: ["invisibility", "Unsichtbarkeit", "invisibilité", "невидимость", "görünmezlik"]  
> JUMP: ["jump_boost", "Sprungkraft", "coup_de_pouce", "ПРЫГУЧЕСТЬ", "atlama_kuvvetlendirme"]  
> LEVITATION: ["levitation", "Schwebekraft", "lévitation", "ЛЕВИТАЦИЯ", "levitasyon"]  
> LUCK: ["luck", "Glück", "chance", "УДАЧА", "şans"]  
> SLOW_DIGGING: ["mining_fatigue", "Abbaulähmung", "fatigue_minière", "УСТАЛОСТЬ", "madencilik_yorgunluğu"]  
> POISON: ["poison", "Vergiftung", "poison", "ОТРАВЛЕНИЕ", "zehir"]  
> REGENERATION: ["regeneration", "Regeneration", "régénération", "РЕГЕНЕРАЦИЯ", "rejenerasyon"]  
> DAMAGE_RESISTANCE: ["resistance", "Resistenz", "résistance", "СОПРОТИВЛЕНИЕ", "direnç"]  
> SATURATION: ["saturation", "Sättigung", "saturation", "НАСЫЩЕНИЕ", "doygunluk"]  
> SLOW_FALLING: ["slow_falling", "Sanfter_Fall", "chute_lente", "МЕДЛЕННОЕ_ПАДЕНИЕ", "yavaş_düşen"]  
> SLOW: ["slowness", "Langsamkeit", "lenteur", "МЕДЛИТЕЛЬНОСТЬ", "yavaşlık"]  
> INCREASE_DAMAGE: ["strength", "Stärke", "force", "СИЛА", "kuvvet"]  
> WATER_BREATHING: ["water_breathing", "Unterwasseratmung", "water_respiration", "ПОДВОДНОЕ_ДЫХАНИЕ", "su_nefesi"]  
> WEAKNESS: ["weakness", "Schwäche", "faiblesse", "СЛАБОСТЬ", "zayıflık"]  
> WITHER: ["wither", "Ausdörrung", "garrot", "ИССУЩЕНИЕ", "solmak"]  
> DARKNESS: ["darkness", "Dunkelheit", "dark_nuit", "ТЬМА", "Karanlık"]
> SOULBOUND: ["soulbound", "Seelengebunden", "lié à l'âme", "душевный", "ruha bağlı"]

<br>
<br>
Your language is not shown? You can translate it on your own!  
Just translate all the Effects FROM THE SAME language into your language, and then choose the language that is was before.  
An example:
> CONFUSION: ["HERE_IS_YOUR_TRANSLATION","Übelkeit", "nausées", "ТОШНОТА",  "mide_bulantısı"]  
> NIGHT_VISION: ["HERE_IS_YOUR_TRANSLATION", "Nachtsicht", "nuit_vision", "НОЧНОЕ_ЗРЕНИЕ", "gece_görüşü"]  
now you have to choose the language `en` because you wrote it into the english's placeholder.