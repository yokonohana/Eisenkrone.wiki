# SkillDefinition

**Пакет:** `com.zweihander.eisenkrone.core.skills`
**Слой:** Content Layer

## Что делает
Неизменяемое (record) описание одного навыка: отображаемое имя, описание, привязка к атрибуту, тип навыка и список фокусов (focuses). Хранится в [[SkillRegistry]], загружается из JSON через `CODEC`.

## Компоненты (record)

| Компонент | Тип | Описание |
|---|---|---|
| `display_name` | `String` | Имя навыка для отображения игроку. |
| `desc` | `String` | Текстовое описание навыка. |
| `primary_attr` | `Attribute` | Атрибут, с которым связан навык (например, Brawn, Agility). |
| `type` | `SkillType` | Тип навыка. |
| `focuses` | `List<String>` | Список фокусов навыка. По умолчанию — пустой список, если поле отсутствует в JSON. |

Так как это `record`, для каждого компонента автоматически создаётся геттер с тем же именем (например, `display_name()`), отдельно не документируется.

## Поля

| Поле | Тип | Описание |
|---|---|---|
| `CODEC` | `Codec<SkillDefinition>` | Статический Codec для сериализации/десериализации из JSON через `RecordCodecBuilder`. |

---

### `CODEC`
**Описание:**
Codec для (де)сериализации `SkillDefinition` из/в JSON. Собран через `RecordCodecBuilder.create`, поле за полем.

| Параметры | Тип | Описание |
|---|---|---|
| — | — | Не метод, статическое поле. |

**Возвращает:**
`Codec<SkillDefinition>`

**Особенности маппинга полей:**

| JSON-поле | Codec | Обязательность |
|---|---|---|
| `display_name` | `Codec.STRING` | обязательное |
| `desc` | `Codec.STRING` | обязательное |
| `primary_attr` | `Attribute.CODEC` | обязательное |
| `type` | `SkillType.CODEC` | обязательное |
| `focuses` | `Codec.STRING.listOf()` | опциональное, по умолчанию `List.of()` |

---

## Связанные классы
- [[SkillRegistry]] — где хранятся все `SkillDefinition`
- [[Attribute]] — тип для `primary_attr`
- [[SkillType]] — тип для `type`