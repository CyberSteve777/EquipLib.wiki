This library takes inspiration from Terraria's armor sets, where one can have several wearable items for same armor slot, or simply be made from different materials but provide same boosts and its items can be mixed in order to achieve (examples - [jungle armor](https://terraria.wiki.gg/wiki/Jungle_armor) and [ancient cobalt armor](https://terraria.wiki.gg/wiki/Ancient_Cobalt_armor)). To achieve such possibility, you need to utilize the following class:


# EffectArmorSet

`EffectArmorset` is an abstract class that implements the idea above. To distinguish armor sets between each other, an id in form of `ResourceLocation` is used, which has to be passed in constructor. It implements `IEffectArmorSetExtension` interface, which has definition for these methods:
1) `EffectList getEffectsWhenWearing(LivingEntity entity)`

    This method is called every tick, and here you should define your logic of which effects should the `entity` have when wearing **ANY** piece of the set, though, you can check the `entity`'s equipment slot. In the end, you have to return the `EffectList` that will represent the effects. 
2) `EffectList getEffectsForSelfWhenHit(DamageSource source, LivingEntity wearer, float amount);`
3) ``