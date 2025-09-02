EqipLib provides 2 helper classes at the moment of writing: `EffectListHelper`, that handles some (applying/removing)-related stuff, and `ArmorSetHelper`, that work with armorset-related stuff. Quick overview:

## ArmorSetHelper
`ArmorSetHelper.hasFullEffectSetArmorOn(LivingEntity entity, EffectArmorSet set)` - method for checking if `LivingEntity` has currently equipped in all its available slots the items from some `EffectArmorSet`

## EffectListHelper
1) `EffectListHelper.checkIfNeedToApply(LivingEntity entity, EffectList effects)` - checks if any effect from EffectList needs to be applied to entity
2) `EffectListHelper.addEffects(LivingEntity entity, EffectList effects, LivingEntity attacker)` - applies the effects from list to the entity with attacker being as reason
3) `EffectListHelper.addEffects(LivingEntity entity, EffectList effects)` - applies the effects from list to the entity in case attacker isn't present. Сalls method above with attacker being `null`
4) `EffectListHelper.removeEffects(LivingEntity entity, EffectList effects)` - removes the effects that are in list from entity. Effect is removed only if its amplifier on entity matches the amplifier from list