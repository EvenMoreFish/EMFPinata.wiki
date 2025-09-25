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

## Entity Type
Entity types can be configured using the `entity-type` key. You can use any vanilla entity, or a custom mob plugin listed below:

| Plugin     | Example                       | Description                                       |
|------------|-------------------------------|---------------------------------------------------|
| MythicMobs | `mythic:SkeletonKing`         | Spawns a MythicMob entity.                        |

## Display Name
The Pinata's display name is configured using the `display-name` key. This can be anything, and supports [MiniMessage](https://docs.advntr.dev/minimessage/format.html) formatting.

## Health
The Pinata's health is configured using the `health` key. This can make your Pinatas more difficult to kill.

## Glowing
The Pinata can be set to glowing with the `glowing` key. This will apply a white glowing outline around the entity.

This color can be changed from white with the `glow-color` key, and supports the following colors:
AQUA, BLACK, BLUE, DARK_AQUA, DARK_BLUE, DARK_GRAY, DARK_GREEN, DARK_PURPLE, DARK_RED, GOLD, GRAY, GREEN, LIGHT_PURPLE, RED, WHITE, YELLOW

## Silent
The Pinata can be made silent with the `silent` key. This will stop the entity from making any sounds.

## Awareness
The Pinata can have its awareness removed with the `has-awareness` key. This will prevent the entity from wandering around.

## Rewards
The Pinata can be assigned rewards using the `rewards` key. For valid rewards, see the EvenMoreFish wiki:
https://evenmorefish.github.io/EvenMoreFish/docs/configuration/reward-types
- `rewards` Is the list of rewards that should be given when the Piñata is killed. This uses EvenMoreFish's RewardType system.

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