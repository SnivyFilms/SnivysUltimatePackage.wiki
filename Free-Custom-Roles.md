Free Custom Roles is a system that allows users to make their own custom roles. 

20 is available out of the box. This is basically unsupported by me, I just wanted to give an option to make custom roles for server owners without much fuss

> [!CAUTION]
> There are 2 additional plugins, `SnivysFreeCustomRolesOC.dll` and `SnivysFreeCustomRolesSC.dll`, this will be functionally unsupported and only made for the people who want extra custom role slots for customization. `SnivysFreeCustomRolesOC.dll` is for `SnivysUltimatePackageOneConfig.dll`, with `SnivysFreeCustomRolesSC.dll` is for `SnivysUltimatePackage.dll`, as each uses calls from its respective parent plugin.

# Making a custom role from a free custom role.

Making a free custom role is as best of my ability, easy as possible, below is the default .yml configuration for one.

```yaml
free_custom_roles1:
- chance: 0
  start_team: Other
  id: 101
  role: None
  max_health: 100
  name: 'Free Custom Role 1'
  description: 'Free Custom Role'
  custom_info: 'Free Custom Role'
  custom_abilities: []
  inventory: []
  ammo: {}
  spawn_properties:
    limit: 0
    dynamic_spawn_points: []
    static_spawn_points: []
    role_spawn_points: []
    room_spawn_points: []
    locker_spawn_points: []
  keep_position_on_spawn: false
  keep_inventory_on_spawn: false
  removal_kills_player: true
  keep_role_on_death: false
  spawn_chance: 0
  ignore_spawn_system: false
  keep_role_on_changing_role: false
  broadcast:
  # The broadcast content
    content: ''
    # The broadcast duration
    duration: 10
    # The broadcast type
    type: Normal
    # Indicates whether the broadcast should be shown
    show: true
  display_custom_item_messages: true
  scale:
    x: 1
    y: 1
    z: 1
  gravity: 
  custom_role_f_f_multiplier: {}
  console_message: 'You have spawned as a custom role!'
  ability_usage: 'Enter ".special" in the console to use your ability. If you have multiple abilities, you can use this command to cycle through them, or specify the one to use with ".special ROLENAME AbilityNum"'
```

Parameter | Description
:---: | :------
Chance | Determines the chance (0-100) of it the role spawning
Start Team | [Reference this](https://github.com/SnivyFilms/SnivysUltimatePackage/wiki/Custom-Roles-API)
Id | The identifier by uint for the custom role. This must be unique per custom role.
Role | This determines the role that the player will be.
Max Health | Determines the max health of the custom role
Name | This is what will be shown **TO THE PLAYER** when they get the custom role
Description | This is where you should give extra information for the player when they get the custom role
Custom Info | This is what will be shown to other players
Custom Abilities | This will grant custom abilities to the role. [Reference this](https://github.com/SnivyFilms/SnivysUltimatePackage/wiki/Custom-Abilities) for custom abilities. Adding a custom ability is easy, all you need to do is provide the `ability_type`, I.E. `ability_type: 'RestrictedEscape'` to add Restricted Escape, it should populate the config on server restart once you do that to give all other options for Restricted Escape.
Inventory | Gives a list of items that the player will get at when they spawn in. You can include custom items too with their name
Ammo | Gives a list of ammo that the player will get when they spawn in.
Spawn Properties Limit | This determines how many of the custom role can spawn in per round. 0 = None.
Spawn Properties Spawn Points | There's different spawn points that can be used, Dynamic, Static, and Role should be used the most, Static for surface and if you have fixed locations, Dynamic will put you on a side of a door, and Role will use a role spawn point (such as ClassD for Class-D cells). If empty it will use the default spawn location for that role.
Keep Position On Spawn | This will determine if your previous location will be saved when you spawn in as a custom role. Generally you can get away with false but is useful for MTF and CI spawns.
Keep Inventory On Spawn | This will determine if your previous inventory will be saved.
Removal Kills Player | If a player looses a custom role somehow that isnt by in-game death, This will kill them. Best to keep it true.
Keep Role On Death | If a player dies with the custom role, it will keep it if true. Best to keep it false.
Spawn Chance | Unused, Use Chance instead.
Ignore Spawn System | If true, this will not use the spawn system when spawning in. Useful if you want admin or event only custom roles.
Keep Role On Changing Role | If the player swaps role, it will determine if they keep the custom role. Best to leave it false.
Broadcasts | Unused
Display Custom Item Messages | Shows to the player if they pickup or equip a custom item. Best to leave it true.
Scale | Unused, Use Scale Ability instead.
Gravity | Unused, Use Gravity Adjuster instead.
Custom Role Friendly Fire Multiplier | Unused.
Console Message | What it says in the player console when they get a custom role
Ability Usage | What it says in the player console if they get an ability