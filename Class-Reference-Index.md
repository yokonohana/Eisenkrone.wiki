# Class Reference Index

Полный список классов проекта, сгруппированных по слоям. Ссылки на ещё не оформленные страницы — рабочие (просто ведут на пустую страницу создания в GitHub Wiki, пока страница не будет сохранена).

## Content Layer

| Класс | Описание |
|---|---|
| [[SkillDefinition]] | Неизменяемое описание одного навыка (имя, атрибут, тип, фокусы) |
| [[SkillRegistry]] | Реестр всех `SkillDefinition`, поиск по `ResourceLocation` |
| [[CareerDefinition]] | Описание одной карьеры |
| [[CareerRegistry]] | Реестр карьер |
| [[AncestryDefinition]] | Описание происхождения (расы) |
| [[AncestryRegistry]] | Реестр происхождений |
| [[CodeX]] | Общие утилиты для Codec / StreamCodec |

## Runtime Data Layer

| Класс | Описание |
|---|---|
| [[AttributeModifier]] | Record-модификатор атрибута |
| [[AttributeContainer]] | Контейнер атрибутов персонажа |
| [[AttributeInstance]] | Base + модификаторы = итог для одного атрибута |
| [[AppliedModifier]] | Применённый модификатор атрибута |
| [[SkillsContainer]] | Контейнер навыков персонажа |
| [[SkillsInstance]] | Base + модификаторы = итог для одного навыка |
| [[AppliedSkillModifier]] | Применённый модификатор навыка |
| [[SkillStage]] | Enum: NOVICE / APPRENTICE / JOURNEYMAN / MASTER |

## Business Logic

| Класс | Описание |
|---|---|
| [[CareerInstance]] | Покупка advance'ов (bonus/skill/talent), лимиты |
| [[AdvanceLimitExceededException]] | Исключение при превышении лимита покупок |

## Service Layer

| Класс | Описание |
|---|---|
| [[AdvancePurchaseService]] | Координация покупок между контейнерами, ancestry-модификаторы, roll'ы, экономика опыта |

## UI System

| Класс | Описание |
|---|---|
| [[AncestryChoiceScreen]] | Экран выбора происхождения при создании персонажа |
| [[RollAttributesScreen]] | Экран броска атрибутов |
| [[CareerChoiceScreen]] | Экран выбора карьеры |
| [[GeneralTabScreen]] | Вкладка "Общее" в инвентаре персонажа |
| [[SkillsTabScreen]] | Вкладка "Навыки" |
| [[TalentsTabScreen]] | Вкладка "Таланты" |
| [[CharacterSnapshotPayload]] | Снимок состояния персонажа для sync сервер→клиент |

## Game Integration

| Класс | Описание |
|---|---|
| [[GameSystemHook]] | Связь атрибутов с игровыми механиками (например, формула HP) |

---

## Как добавить класс в индекс

1. Оформить страницу класса по шаблону (см. пример — [[SkillRegistry]])
2. Добавить строку в соответствующую секцию этой таблицы
3. Добавить обратную ссылку в раздел "Связанные классы" на смежных страницах

## См. также

- [[Architecture Overview]] — как слои связаны между собой
- [[Home]] — общая навигация по вики