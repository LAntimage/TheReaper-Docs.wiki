ABaseEntity - существо, которое может использовать способности, получать баффы и которому можно наносить урон

## Protected Properties

- `UPaperSpriteComponent* ShadowSprite`
- Спрайт тени

***

- `class UWidgetComponent* CharacterBar`
- Виджет CharacterBar

***

- `int32 ZOrder` = 0
- Ордер отображения

***

- `int32 EntityHealth` = 0
- Здоровье существа

***

- `bool bUseShadowSprite` = true
- Использовать ли спрайт тени для существа

***

- `bool bUseCharacterBar` = false
- Использовать ли CharacterBar для существа

***

- `EZOrderGroup ZOrderGroup` = EZOrderGroup::Entity
- Группа ордера отображения

***

- `int32 EntityHealthMax` = 0
- Максимальный запас здоровья существа

***

- `int32 EntityArmor` = 0
- Броня существа

***

- `int32 EntityDamage` = 0
- Урон существа

***

- `int32 EntityBonusMoveSpeed` = 0
- Бонусный мув спид существа

***

- `UWeaponContainer* WeaponContainer`
- Контейнер для оружия