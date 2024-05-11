Default Config:
```
pinatas:
  example:
    entity-type: llama
    display-name: "<aqua><bold>Example Piñata"
    health: 120
    glowing: true
    glow-color: AQUA
    silent: true
    # Uses EvenMoreFish's RewardTypes (Like in the catch-event for example)
    rewards:
      - "ITEM:STONE,10"
```

What does each setting do?

- `entity-type` Controls the Piñata's EntityType.
- `display-name` Controls the Piñata's display name. It uses [MiniMessage](https://docs.advntr.dev/minimessage/format.html) formatting.
- `health` Controls the Piñata's health.
- `glowing` Should the Piñata glow?
- `glow-color` If the Piñata is glowing, which color should it be?
- `silent` Controls whether the Piñata makes noise or not.
- `rewards` Is the list of rewards that should be given when the Piñata is killed. This uses EvenMoreFish's RewardType system.

You can add more Piñatas just like you would fish in the EvenMoreFish plugin. Any missing values will use the default config.