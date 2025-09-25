## Default Config:
```
id: default
disabled: false
entity-type: llama
display-name: "<aqua><bold>Default Piñata"
health: 120
glowing: true
glow-color: AQUA
silent: true
has-awareness: true
rewards:
  - "MESSAGE:<gold>You killed the piñata!"
  - "ITEM:DIAMOND,5"
```

## ID
The Piñata ID is configured with the `id` key. This is the only required key, and will be used to identify the Piñata in the command and reward type.

## Disabled
The Piñata can be disabled with the `disabled` key. This will stop the plugin from loading this Piñata.

## Entity Type
Entity types can be configured with the `entity-type` key. Valid configurations are listed below:

| Plugin     | Example                       | Description                                       |
|------------|-------------------------------|---------------------------------------------------|
| None       | `llama`                       | Spawns a vanilla entity.                          |
| MythicMobs | `mythic:SkeletonKing`         | Spawns a MythicMob entity.                        |

## Display Name
The Piñata's display name is configured with the `display-name` key. This can be anything, and supports [MiniMessage](https://docs.advntr.dev/minimessage/format.html) formatting.

## Health
The Piñata's health is configured with the `health` key. This can make your Piñatas more difficult to kill.

## Glowing
The Piñata can be set to glowing with the `glowing` key. This will apply a white glowing outline around the entity.

This color can be changed from white with the `glow-color` key, and supports the following colors:
AQUA, BLACK, BLUE, DARK_AQUA, DARK_BLUE, DARK_GRAY, DARK_GREEN, DARK_PURPLE, DARK_RED, GOLD, GRAY, GREEN, LIGHT_PURPLE, RED, WHITE, YELLOW

## Silent
The Piñata can be made silent with the `silent` key. This will stop the entity from making any sounds.

## Awareness
The Piñata can have its awareness removed with the `has-awareness` key. This will prevent the entity from wandering around.

## Rewards
The Piñata can be assigned rewards using the `rewards` key. For valid rewards, see the EvenMoreFish wiki:
https://evenmorefish.github.io/EvenMoreFish/docs/configuration/reward-types

## Hooking into EvenMoreFish:

To hook into EvenMoreFish, the plugin provides a custom RewardType that you can use.

Here is an example fish:
```
fish:
  Default_Pinata:
    item:
      material: air
      displayname: "<gray><bold>Default Piñata"
    catch-event:
      - "PINATA:default"
```
Setting the material to air will remove the fish item, and using the catch-event to spawn the Piñata will give the illusion that you caught the piñata itself.

This does have a limitation, in that the piñata will spawn at the hook's location instead of being reeled in like a normal fish.

## Command

To access the /emfpinata command, you need the `emfpinata.command` permission.

## Admin Command

To spawn a piñata using a command, you can use `/emfpinata pinata [name]`. This will spawn a piñata at your exact location, and is helpful for testing them before adding them to your fish configs.