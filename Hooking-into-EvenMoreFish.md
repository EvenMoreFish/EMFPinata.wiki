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