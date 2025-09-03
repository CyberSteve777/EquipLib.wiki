# EffectMeta

`EffectMeta` is a record that represent some metadata for your `MobEffect`. Actually, it's a bit stripped version of `MobEffectInstance.Details` class, but has public access. Its fields are `int duration`, `int amplifier`, `boolean ambient`, `boolean showParticles`, `boolean showIcon`. Has StreamCodec just in case you need it

# EffectList
`EffectList` is a record that will be used very commonly when implementing your "effect items", that stores for each `Holder<MobEffect>` related `EffectMeta`. Note that it will crash if you try to pass same mob effect several times. 

There are two ways of creating `EffectList`:
1) via `EffectList.getEmptyList()` to make an empty effect list
2) via `EffectList.Builder()`. You can add your own effects with specific properties via different methods:
    - `addEffectWithMeta(Holder<MobEffect> effect, EffectMeta meta)`: simply puts the effect and meta in list
    - `addEffect(Holder<MobEffect> effect, int duration, int amplifier, boolean ambient, boolean showParticles, boolean showIcon)`: creates `EffectMeta` from passed arguments and calls `Builder.addEffectWithMeta(Holder<MobEffect> effect, EffectMeta meta)` to put it in list.
    - `addInfiniteEffect(Holder<MobEffect> effect, int amplifier, boolean ambient, boolean showParticles, boolean showIcon)`: calls method above with arguments that are passed to the method and duration being equal to `MobEffectInstance.INFINITE_DURATION`, which is `-1` for now
    - `addFromMobEffectInstance(MobEffectInstance instance)`: deserializes passed MobEffectInstance and puts its effect into list with `EffectMeta` created from the instance content

After creating the list, access the elements via `.data()` method (returns `ConcurrentHashMap`), or edit some data via `setNewMetaForEffect(Holder<MobEffect> effect, EffectMeta meta)`, or remove effect from list via `removeEffect(Holder<MobEffect> effect)`
