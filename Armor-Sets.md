# Disclaimer
Before you start reading please make sure you have read [this](https://github.com/CyberSteve777/EquipLib/wiki/Common-util-classes) wiki page about some common classes

# EffectArmorSet

This library takes inspiration from Terraria's armor sets, where one can have several wearable items for same armor slot, or simply be made from different materials but provide same boosts and its items can be mixed in order to achieve (examples - [jungle armor](https://terraria.wiki.gg/wiki/Jungle_armor) and [ancient cobalt armor](https://terraria.wiki.gg/wiki/Ancient_Cobalt_armor)). To achieve such possibility, you need to utilize the following class - `EffectArmorSet`

`EffectArmorset` is an abstract class that implements the idea above. To distinguish armor sets between each other, an id in form of `ResourceLocation` is used, which has to be passed in constructor. It implements `IEffectArmorSetExtension` interface, which has definition for these methods:
1) `EffectList getEffectsWhenWearing(LivingEntity entity)`

    This method is called every tick, and here you should define your logic of which effects should the `entity` have when wearing **ANY** piece of the set, though, you can check the `entity`'s equipment slot. In the end, you have to return the `EffectList` that will represent the effects. 
2) `EffectList getEffectsForSelfWhenHit(DamageSource source, LivingEntity wearer, float amount)`

   This method is called when wearer of set gets hurt, and here you should define your logic of which effects should the `wearer` receive when wearing **ANY** piece of the set, though, you can check the `wearer`'s equipment slot. To help with defining effects, `DamageSource` and amount of damage are passed. In the end, you need to return the resulted `EffectList`
3) `EffectList getEffectsForAttackerWhenHit(DamageSource source, LivingEntity wearer, float amount)`

   This called when wearer of set gets hurt, and here you should define your logic of which effects should the attacker receive when wearing **ANY** piece of the set, though, you can check the `wearer`'s equipment slot. To help with defining effects, `DamageSource` and amount of damage are passed. Even though `attacker` isn't passed directly, you can get it from `DamageSource`, and it will be an instance of `LivingEntity`. As always, you need to return the resulted `EffectList`

Since `EffectArmorSet` is an abstract class, you'll need to provide your implementation. Here's a little example:
```java
public class YourEffectArmorSet extends EffectArmorSet {
    public YourEffectArmorSet (ResourceLocation id) {
        super(id);
    }

    @Override
    public EffectList getEffectsWhenWearing(LivingEntity entity) {
        // your logic goes here...
        return EffectList.getEmptyList(); // example return
    }

    @Override
    public EffectList getEffectsForSelfWhenHit(DamageSource source, LivingEntity target, float amount) {
        // your logic goes here...
        return EffectList.getEmptyList(); // example return
    }

    @Override
    public EffectList getEffectsForAttackerWhenHit(DamageSource source, LivingEntity target, float amount) {
        // your logic goes here...
        return EffectList.getEmptyList(); // example return
    }
}
```

Can I make an effect armor set that will work only when full set is worn? Yes, but you don't have to, since I made a special class for you. Here goes the...

## FullEffectArmorSet
`FullEffectArmorSet` is a complete class (not abstract) that has definition for all methods above, including the check if wearer actually has the full set on. However, if you you look at the constructor, you might get confused: what are these Functions and TriFunctions? Well, those are equivalents of parent class methods, provided in form of "function as object". You still can (and actually should) create methods with same arguments, however, they **shouldn't** be named as root interface's methods and overridden. Instead, make those methods static and pass them in constructor, like in following example:

```java
// Note that in this example armor set does nothing, and thus, a filler is passed in both cases if you need to apply effects to wearer or to attacker
public class YourArmorSet extends FullEffectArmorSet {
    public YourArmorSet(ResourceLocation id) {
        super(id, YourArmorSet::fillerSelf, YourArmorSet::fillerHit, YourArmorSet::fillerHit);
    }

    static EffectList fillerSelf(LivingEntity entity) {
        // your logic goes here...
        return EffectList.getEmptyList(); // example return
    }

    static EffectList fillerHit(DamageSource source, LivingEntity target, float amount) {
        // your logic goes here...
        return EffectList.getEmptyList(); // example return
    }
}
```

Now, after you made your set, you want your armor items be a part of the set. To make this happen, simply implement your armor item class from `IEffectArmorItem` interface and defining `getEffectArmorSet` method. Here goes a little example:
```java
public class YourArmorItem extends ArmorItem implements IEffectArmorItem {
    protected EffectArmorSet set; // decide accessibility on your own

    public YourArmorItem(Holder<ArmorMaterial> material, Type type, Properties settings, EffectArmorSet set) {
        super(material, type, settings);
        this.set = set;
    }

    @Override
    public EffectArmorSet getEffectArmorSet() {
        return set;
    }
}
```

**Little advice**: initialize your armor sets before passing them to constructor of your armor items to avoid possible errors.