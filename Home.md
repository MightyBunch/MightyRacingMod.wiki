# Getting Started

All commands for this mod start with `/mightyracing`, or you can use `/mr` shortcut.

## TRACK

To begin, players need to construct a race track. Each race track must have one start-finish line and at least 1 sector, with a maximum of 100 sectors.

To create a start-finish line, place a repeating command block at the desired location and enter the command:
```
/mightyracing track [targets] lap [number]
```

Here, `[targets]` represents all players for whom you want the passage through the start-finish line to be counted. How to identify which racers are passing through it? It's straightforward. For example, you can use `@a[dx=10,dy=5,dz=5]`. This means that all players (`@a`) within a specific area are targeted to execute the command:
![Unnamed](https://github.com/MightyBunch/MightyRacingMod/assets/117296149/dc79bf8e-a9f4-44d6-9fe5-926a2cb46e35)
If you don't understand this or need more information, you can refer to the [Target Selectors](https://minecraft.fandom.com/wiki/Target_selectors) on the Minecraft Wiki.

Please note that the designated area should be at least 4 blocks long, as a player moving at high speed might pass through the area too quickly, causing the command to not work.

`[number]` indicates sector number, you need to go through all previous sectors for your lap to be counted. This is done to prevent shortcutting the track. For example, if you set the number to 10, only if a player who passed through 9 sector will get their lap counted. Conversely, if set to 2, passing through just 1 sector will suffice.

So, the final command in the command block might look like this:
```
/mightyracing track @a[dx=-18,dy=8,dz=-5] lap 10
```

Similarly, to create a sector, use the command:
```
/mightyracing track [targets] sector [number]
```

Here, `[targets]` and work the same way as described above for the start-finish line, but `[number]` represents the sector number. For example, if you have 3 sectors on the track, you would use 1 for the first sector, 2 for the second sector, and 3 for the third sector.
```
/mightyracing track @a[dx=21,dy=5,dz=-6] sector 1
```

You may also want to create a pit lane, and consequently, it requires a separate entry and exit line.
To create the entry line for the pit lane, simply use the command for a sector but replace "sector" with "pitentry". It's recommended to place the pit entry line near the corresponding sector, and "number" in the command needs to be the same as the number of that sector:
![Unnamed1](https://github.com/MightyBunch/MightyRacingMod/assets/117296149/55172a8f-b3cf-4585-8ff2-76396d3801c2)
```
/mightyracing track @a[dx=19,dy=6,dz=7] pitentry 9
```

To create the exit line, use the command for a lap but replace "lap" with "pitexit". It is recommended to place it near the start-finish line (just like pitentry and sector). Number is the same as in "lap" command.
```
/mightyracing track @a[dx=19,dy=6,dz=7] pitexit 10
```


```
/mightyracing track [targets] pitstop [durability]
```
It's an additional command that needs to be placed in a command block near the box of a driver, like when a real life driver would change their tires. It's really don't needed on default, and only will do something during races with durability enabled. Then, when a command block executes, a target of that command will restore their durability on the rate of `[durability]`/tick. But more on that later.

## RACESTATUS

With `[track]` covered, let's move on to the `[system]` commands. You can either create separate command blocks with buttons for players to use, or input them manually, but all are accessible only if your permission level is >= 2 (similar to `[track]` commands).
```
/mightyracing system racestatus [status] ...
```

This command is used to change the race status. There are 4 possible statuses:

1. OFFLINE
```
/mightyracing system racestatus offline
```
This is the default mode where nothing happens.

2. FREE PRACTICE
```
/mightyracing system racestatus practice [trackname]
```

In this mode, players can practice driving around the track freely. The times set by players are saved across free practices, so when you stop it and start again, or stop server and start again, times will be loaded from memory. The scoreboard displays the best times of all drivers. `[trackname]` is the name of your track. After entering this command, all times set during practice will be associated with this track. It's necessary for the mod to distinguish times set on one track from times set on another.
```
/mightyracing system racestatus practice Monza
```

3. QUALIFICATION
```
/mightyracing system racestatus quali [minutes]
```

In this mode, players attempt to set a time within a specified period. `[minutes]` determines the duration of the qualification session. The scoreboard displays the times of the drivers and their positions relative to the times. Once the qualification session ends, players are given the opportunity to finish the lap they are currently on, and upon completion of this lap, the driver is considered to have finished. When all drivers finish, the qualification session will end.
```
/mightyracing system racestatus quali 10
```

In addition, simply changing the mode to qualification will not start the countdown, and players will not be able to set their times yet. To start the qualification, you need to enter the command:
```
/mightyracing system start quali
```

This is necessary to allow drivers to prepare before the start of the qualification.

4. GRAND PRIX
```
/mightyracing system racestatus racing [laps] [args]
```

In this mode, drivers compete against each other on the track for several laps, the number of which is specified in `[laps]`. The scoreboard displays the positions of the drivers and how many laps and sectors they have completed (the more laps and sectors completed, the higher they are in the table). Additionally, the player with the fastest lap of the race is highlighted in purple, and when any driver sets the fastest lap, a message is displayed in the chat for all drivers to see.
`[args]` are optional values, you can add the to the command in any order. `maxdurability` sets max durability, more on that later, 0 by default and durability feature will be disabled; `pitstops` determines how many pitstops a driver needs to made to not be disqualified from the race, 0 by default.
```
/mightyracing system racestatus racing 50
```

Similarly to the qualification, there is an additional command to start the race. Until you use it, the race will not begin. This is necessary to give drivers time to line up on the starting grid:
```
/mightyracing system start race
```

## STATUS

```
/mightyracing system status [targets] [driver/normal]
```

This command is used to designate a player as a driver or exclude them from the drivers. Only drivers participate in free practice, qualification, and grand prix, and accordingly, only they are displayed on the scoreboard. A player can be assigned freely as a driver only during FREE PRACTICE or OFFLINE. During GRAND PRIX or QUALIFICATION a player can become a driver only until `start race/qualy` command was used, so basically until race/qualy start. A driver can be removed at any time. `[targets]` denotes whom to designate as a driver/remove from drivers.

For convenience, this command can be inserted into a command block. To assign a player as a driver:
```
/mightyracing system status @p driver
```

To remove them from drivers:
```
/mightyracing system status @p normal
```

## TIMERESET
```
/mightyracing system timereset [targets] [trackname]
```

This command allows you to delete the best FREE PRACTICE time from memory for a driver.
`[targets]` specifies for whom to reset the time. `[trackname]` indicates on which track to reset the time for the driver.
For convenience, this command can be inserted into a command block.
```
/mightyracing system timereset @p Monza
```

## STATSRESET
```
/mightyracing system statsreset [targets]
```

This command allows you to delete statistics for a player. More on stats in STATS block below.
`[targets]` specifies for whom to reset the time.
For convenience, this command can be inserted into a command block.
```
/mightyracing system statsreset @p
```

## NAME

In this mod, instead of real player usernames, 3-character nicknames are used, similar to real racing. By default, this nickname is created from the player's username by shortening it to 3 characters and converting all letters to uppercase. However, if desired, the player can change it to another nickname using this command:
```
/mightyracing name [name]
```

Any player can use this command, unlike all other commands, it does not require special permissions. However, if a player is a driver, they can only do so during racestatus OFFLINE. `[name]` indicates the specific nickname to be assigned to the player. This command does not require targets, as the player must enter this command themselves to change their own name. Nicknames cannot be shorter than 3 characters, and if more characters are entered, they will be automatically removed. Additionally, all letters are automatically converted to uppercase.
For example, if a player uses the command:
```
/mightyracing name verstappen
```
Then their nickname displayed on the scoreboard will become "VER".

## SELECT

```
/mightyracing select
```

It's an additional command that helps create selections. After running it, in chat will appear buttons: `[POS1]`, `[POS2]`, `[GENERATE]` and `[CLEAR]`. Pressing `[POS1]`/`[POS2]` will create a selection with your position as a vertex. You can press them in any order and as many times as you want if you need some adjusting. `[GENERATE]` will generate a selector from your selection like `@a[x=0,y=0,z=0,dx=10,dy=10,dz=10]`, that you can use in TRACK commands to determine checkpoint areas. And `[CLEAR]` will clear the selection if you no longer want to see it. Also in some time selection will disappear automatically (or if you rejoin).

## STATS

```
/mightyracing stats [target]
```

It's command that displays racing statistics of a target player in your chat, like racename, wins, podiums etc. `[target]` is not required, running a command without it will just show your stats. And this command does not require any permission, so any player can use it.

## DURABILITY

It's not a command but rather a feature of this mod. In `/mightyracing system racestatus race...` command you can add `maxdurability` argument and provide a number. It will determine how many durability a driver. When a driver drives during a race, his durability will decrease, and it will decrease more if he is not on the ice and depending on speed, so faster means decreasing more. So you can really manage your durability like tires in real life. Also, you can restore durability on pitstops using `/mightyracing track [targets] pitstop [durability]` as said in corresponding paragraph. If you don't like it, you can just completle ignore that entire feature - without `maxrurability` argument in `race` command feature will be disabled.

## CONFIG

Mod provides some configurations that you can change in config file: `congif/mightyracing.properties`. All settings already have explanations in the config file itself, and here is just the duplicate of entire file for you to see:

```
# Setting this to false allows lapped drivers to complete all their laps, even after another driver finishes.
# Default: true
auto_finish=true

# This setting determines how many checkpoints can be skipped for the next one to count. A value of 0 means all previous checkpoints must be passed.
# Min: 0
# Max: 10
# Default: 0
checkpoint_precision=0

# This setting controls whether broadcast messages (e.g. new fastest lap or racestatus changes) are sent to all players or only drivers.
# Default: true
broadcast_only_to_drivers=true

# This setting allows you to disable driver stats.
# Default: true
stats_enable=true

# This setting defines what will be displayed when using the mightyracing stats command.
# Accepted values: racename, wins, secondplaces, thirdplaces, podiums, fastestlaps, races, poles, highestracefinish, highestgridposition
# Default: racename, wins, podiums, fastestlaps, races, poles
stats_format=racename, wins, podiums, fastestlaps, races, poles

# ================DURABILITY SYSTEM================

# This setting determines whether the driver's vehicle (if they have one) will be destroyed when durability reaches zero.
# Default: true
destroy_vehicle=true

# This setting controls how much speed influences overall durability reduction.
# Min: 0.0
# Max: 1000.0
# Default: 100.0
default_modif=100.0

# This setting controls how linearly durability decreases relative to speed. A value of 1 means a linear relationship.
# Min: 0.0
# Max: 10.0
# Default: 0.8
default_power=0.8

# This setting controls how much speed influences overall durability reduction when the driver is on the blocks listed below.
# Min: 0.0
# Max: 1000.0
# Default: 2.0
special_modif=2.0

# This setting controls how linearly durability decreases relative to speed when the driver is on the blocks listed below. A value of 1 means a linear relationship.
# Min: 0.0
# Max: 10.0
# Default: 3.0
special_power=3.0

# This setting defines the blocks for the above settings.
# Default: minecraft:ice, minecraft:packed_ice, minecraft:blue_ice, minecraft:air
special_blocks=minecraft:ice, minecraft:packed_ice, minecraft:blue_ice, minecraft:air
```

##

That's all! If you have any questions, feel free to ask them in the [Issues](https://github.com/MightyBunch/MightyRacingMod/issues) section.