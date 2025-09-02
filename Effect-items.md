**Disclaimer**: Before you start reading please make sure you have read [this](https://github.com/CyberSteve777/EquipLib/wiki/Common-util-classes) and [this](https://github.com/CyberSteve777/EquipLib/wiki/Armor-Sets) wiki pages.

**Disclaimer 2**: This page very likely will be updated in future, since the base interface provides only 2 methods at the moment of writing. Stay tuned for updates!


# Effect items
To create your effect item, you need to implement `IEffectHandHeldItem` interface. It has same structure and logic as `IEffectArmorSetExtension` with a little difference: it provides effects when owner holds it in **main** hand and when owner attacks - effects can be applied both to owner and target.
Little example:
```java
public class YourItem extends Item implements IEffectHandHeldItem {
    public DarknessAxeItem(Properties settings) {
        super(settings);
    }

    @Override
    public EffectList getEffectsWhenInHand(LivingEntity entity) {
        // your logic goes here...
        return EffectList.getEmptyList(); // example return
    }

    @Override
    public EffectList getEffectsForSelfOnAttack(DamageSource source, LivingEntity owner, float amount) {
        // your logic goes here...
        return EffectList.getEmptyList(); // example return
    }

    @Override
    public EffectList getEffectsForTargetOnAttack(DamageSource source, LivingEntity owner, float amount) {
        // your logic goes here...
        return EffectList.getEmptyList(); // example return
    }
}
```