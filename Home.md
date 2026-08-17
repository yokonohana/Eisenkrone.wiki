# Zweihander for Minecraft — Wiki

Документация мода на **Zweihander RPG** для Minecraft (NeoForge 1.21.1).
Мод переносит системы Zweihander (атрибуты, навыки, карьеры, происхождение)
в полноценную игровую механику.

## С чего начать

Если вы новый контрибьютор — читайте в этом порядке:

1. [[Getting Started]] — сборка проекта, зависимости, запуск
2. [[Architecture Overview]] — как связаны слои друг с другом
3. Дальше — по конкретному слою, с которым работаете

## Слои проекта

| Слой | Что внутри |
|---|---|
| [[Content Layer]] | Definition / Registry / JsonLoader, Codec-сериализация |
| [[Runtime Data Layer]] | Container / Instance, Data Attachments |
| [[Business Logic]] | `CareerInstance`, покупка advance'ов, лимиты |
| [[Service Layer]] | `AdvancePurchaseService` и другие hooks |
| [[UI System]] | Screens, networking, snapshot-синхронизация |
| [[Game Integration]] | `GameSystemHook`, формулы (HP и др.) |

## Справочник по классам

Полный список задокументированных классов — на странице [[Class Reference Index]].

## Прочее

- [[Design Decisions]] — почему сделано именно так (архитектурные решения)
- [[Roadmap]] — что дальше, что осознанно отложено (YAGNI)

## Технологии

- Minecraft NeoForge 1.21.1
- Zweihander RPG (лицензированная механическая система): Combat, Brawn,
  Agility, Perception, Intelligence, Willpower, Fellowship