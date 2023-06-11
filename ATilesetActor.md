ATilesetActor используется как любой спрайт, который располагается на карте.

## Protected Properties


- `EZOrderGroup ZOrderGroup` = EZOrderName::Ground
- (BlueprintReadOnly, EditAnywhere, Category = "ZOrder", , meta = (ExposeOnSpawn="true"))
- Группа ордера отображения


***


- `int32 ZOrder` = 0 
- (BlueprintReadOnly, EditAnywhere, Category = "ZOrder", meta = (ExposeOnSpawn="true"))
- Дополнительный ордер отображения


***


- `bool bRandomRotation` = false
- (BlueprintReadOnly, EditAnywhere, Category = "Rotation", meta = (ExposeOnSpawn = "true"))
- Повернуть ли рандомно тайл (обычно нужно для ландшафта, чтобы было разнообразие)


***

## Protected Methods

- `virtual void OnConstruction(const FTransform& Transform) override`
- Вызывает методы `ResetYOffset`, `ResetSpriteZOrder`, `ResetRandomRotation`

## Private Methods

- `void ResetYOffset()`
- Сброс позиции по Y

***

- `void ResetSpriteZOrder()`
- Сброс ордера отображения

***

- `void ResetRandomRotation()`
- Сброс случайного поворота тайла