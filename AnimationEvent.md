![AnimEvent](https://user-images.githubusercontent.com/755461/186283352-d60a91ae-46bd-40c1-b6c9-99b9429a60f3.png)

Addon for [MMORPG Kit](https://assetstore.unity.com/packages/templates/systems/mmorpg-kit-2d-3d-survival-110188) triggers custom game effects with animator events. Adds new InstantiateEffectNoFollow method to GameEntityModel.

### Setup

1. create AnimationEffectDatabase and reference one or more Game Effects for each Animation Event string.
2. add AnimationEvent_Effect or AnimationEvent_EffectTarget event with string parameter, e.g. Death or MortalWound.

### Settings

Reference AnimationEffectDatabase in GameInstance.

### To Do

**BaseCharacterEntity_AnimationEvent**

AnimationEvent_EffectTarget does not work. The tagetEntity returns an error when attempting to 
access CharacterModel from an ItemsContainerEntity reference. GetEntityByObjectId returns null.