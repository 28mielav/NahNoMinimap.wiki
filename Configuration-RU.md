# Настройка конфигурации

[English](Configuration) | **Русский**

Файл находится в `plugins/NahNoMinimap/config.yml`. Сохрани изменения в UTF-8 и выполни `/nm reload`. В YAML важны отступы: используй пробелы, а не табуляцию. При ошибке конфигурация не применится; подробности появятся в консоли.

## Полный конфиг по умолчанию

```yaml
config-version: 1
language: ru
global:
  xaero-minimap: {blocked: true}
  diorama: {blocked: true}
  xaero-worldmap: {blocked: true}
  journeymap: {blocked: true}
  voxelmap: {blocked: true}
  conflux-map: {blocked: true}
resource-pack:
  enabled: true
  provider: none
  rebuild-on-reload: false
alerts:
  enabled: true
  maps:
    xaero-minimap: true
    xaero-worldmap: true
    journeymap: true
    voxelmap: true
    conflux-map: true
    wmap: true
    surveyor-framework: true
  chat: true
  console: true
  notify-on-rejoin: true
worlds:
  enabled: false
  world:
    xaero-minimap: {blocked: true}
    diorama: {blocked: true}
    xaero-worldmap: {blocked: true}
    journeymap: {blocked: true}
    voxelmap: {blocked: true}
    conflux-map: {blocked: true}
  world_nether:
    xaero-minimap: {blocked: true}
    diorama: {blocked: true}
    xaero-worldmap: {blocked: true}
    journeymap: {blocked: true}
    voxelmap: {blocked: true}
    conflux-map: {blocked: true}
  world_the_end:
    xaero-minimap: {blocked: true}
    diorama: {blocked: true}
    xaero-worldmap: {blocked: true}
    journeymap: {blocked: true}
    voxelmap: {blocked: true}
    conflux-map: {blocked: true}
```

Для краткости записи миров приведены в компактном формате YAML: `{blocked: true}` означает то же самое, что вложенная строка `blocked: true` в обычном конфиге. Названия миров на сервере могут отличаться.

## Основные настройки

| Параметр | По умолчанию | Что делает |
|---|---|---|
| `config-version` | `1` | Версия формата конфига. Плагин управляет ею сам; вручную менять не нужно. |
| `language` | `ru` | Имя файла переводов в папке `lang` без `.json`. Например, `ru` использует `ru.json`. Можно добавить собственный язык. |

## Глобальная блокировка

В разделе `global` у каждого мода есть `blocked`: `true` включает ограничение, `false` разрешает мод глобально с учётом настроек миров. Также действуют разрешения на обход. По умолчанию все перечисленные значения — `true`.

| Параметр | За что отвечает |
|---|---|
| `global.xaero-minimap.blocked` | Ограничение Xaero's Minimap. |
| `global.diorama.blocked` | Ограничение Diorama. |
| `global.xaero-worldmap.blocked` | Ограничение Xaero's World Map. |
| `global.journeymap.blocked` | Ограничение JourneyMap. |
| `global.voxelmap.blocked` | Ограничение VoxelMap. |
| `global.conflux-map.blocked` | Ограничение Conflux Map. Полное отключение доступно с версии мода 0.1.15; в более старых версиях ограничивается радар. |

Точки в названиях в таблице показывают вложенность: например, `global.journeymap.blocked` — это `blocked` внутри `journeymap` внутри `global`. Подробности по модам — в [списке поддержки](Supported-Mods-RU).

## Ресурспак

| Параметр | По умолчанию | Что делает |
|---|---|---|
| `resource-pack.enabled` | `true` | Включает интеграцию ресурспака и обработку названия тестового блока. `false` отключает интеграцию. |
| `resource-pack.provider` | `none` | Выбирает плагин ресурспака. `none` и `auto` запускают автоматический выбор; вручную доступны `itemsadder`, `nexo`, `craftengine`, `oraxen`. При автоматическом выборе приоритет именно в этом порядке. |
| `resource-pack.rebuild-on-reload` | `false` | При `true` запрашивает пересборку у провайдера после `/nm reload`, когда созданные файлы изменились. При `false` пересборка вручную. |

Самой пересборки недостаточно: игрок должен получить и принять обновлённый пак. Папки и команды провайдеров описаны в разделе [Ресурспаки](Resource-Packs-RU).

## Уведомления

| Параметр | По умолчанию | Что делает |
|---|---|---|
| `alerts.enabled` | `true` | Общий выключатель уведомлений. При `false` остальные настройки раздела не включат оповещения. |
| `alerts.maps.xaero-minimap` | `true` | Уведомляет о канале Xaero's Minimap. |
| `alerts.maps.xaero-worldmap` | `true` | Уведомляет о канале Xaero's World Map. |
| `alerts.maps.journeymap` | `true` | Уведомляет о каналах JourneyMap. |
| `alerts.maps.voxelmap` | `true` | Уведомляет о канале VoxelMap. |
| `alerts.maps.conflux-map` | `true` | Уведомляет о каналах Conflux Map. |
| `alerts.maps.wmap` | `true` | Уведомляет о сетевом приветствии WMap; карту этот параметр не блокирует. |
| `alerts.maps.surveyor-framework` | `true` | Уведомляет о канале Surveyor Framework. Фреймворк может использоваться разными модами. |
| `alerts.chat` | `true` | Отправляет уведомления в чат администрации с соответствующим разрешением. |
| `alerts.console` | `true` | Записывает уведомления в консоль. |
| `alerts.notify-on-rejoin` | `true` | Разрешает повторное уведомление при обнаружении после нового входа игрока. |

Отдельного надёжного уведомления именно о Diorama нет. Наличие канала само по себе не доказывает, что игрок открыл карту. Настройка прав — в разделе [Команды и разрешения](Commands-and-Permissions-RU).

## Отдельные миры

| Параметр | По умолчанию | Что делает |
|---|---|---|
| `worlds.enabled` | `false` | Включает настройки отдельных миров. При `false` перечисленные ниже миры игнорируются. |
| `worlds.<мир>.<мод>.blocked` | `true` в примерах | Включает ограничение выбранного мода в указанном мире, если настройки миров включены. |

В каждом мире доступны те же шесть модов, что и в `global`. В стандартном примере это `world`, `world_nether` и `world_the_end`; используй реальные имена миров сервера. Если мира или мода в разделе нет, используется глобальное значение.

**Глобальный `blocked: true` имеет приоритет.** Например, чтобы разрешить JourneyMap в большинстве миров и ограничить в Нижнем мире:

```yaml
global:
  journeymap:
    blocked: false
worlds:
  enabled: true
  world_nether:
    journeymap:
      blocked: true
  custom_better_world:
    xaero-minimap:
      blocked: true
```

Здесь показано и добавление кастомного мира. Все миры должны находиться внутри одного раздела `worlds`, повторять этот ключ нельзя. Разрешения обхода для отдельных игроков описаны на странице [Команды и разрешения](Commands-and-Permissions-RU).
