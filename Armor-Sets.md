This library takes inspiration from Terraria's armor sets, where one can have several wearable items for same armor slot, or simply be made from different materials but provide same boosts and its items can be mixed in order to achieve (examples - [jungle armor](https://terraria.wiki.gg/wiki/Jungle_armor) and [ancient cobalt armor](https://terraria.wiki.gg/wiki/Ancient_Cobalt_armor)). To achieve such possibility, you need to utilize the following class:


# EffectArmorSet

`EffectArmorset` is an abstract class that implements the idea above. To distinguish armor sets between each other, an id in form of `ResourceLocation` is used, which has to be passed in constructor. It implements `IEffectArmorSetExtension` interface, which has definition for these methods:
1) `EffectList getEffectsWhenWearing(LivingEntity entity)`

    This method is called every tick, and here you should define your logic of which effects should the `entity` have when wearing **ANY** piece of the set, though, you can check the `entity`'s equipment slot. In the end, you have to return the `EffectList` that will represent the effects. 
2) `EffectList getEffectsForSelfWhenHit(DamageSource source, LivingEntity wearer, float amount)`

   This method is called when wearer of set gets hurt, and here you should define your logic of which effects should the `wearer` receive when wearing **ANY** piece of the set, though, you can check the `wearer`'s equipment slot. To help with defining effects, `DamageSource` and amount of damage are passed. In the end, you need to return the resulted `EffectList`
3) `EffectList getEffectsForAttackerWhenHit(DamageSource source, LivingEntity wearer, float amount)`

   This called when wearer of set gets hurt, and here you should define your logic of which effects should the attacker receive when wearing **ANY** piece of the set, though, you can check the `wearer`'s equipment slot. To help with defining effects, `DamageSource` and amount of damage are passed. Even though `attacker` isn't passed directly, you can get it from `DamageSource`, and it will be an instance of `LivingEntity`. As always, you need to return the resulted `EffectList`