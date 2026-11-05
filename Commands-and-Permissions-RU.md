# Команды и разрешения

[English](Commands-and-Permissions) | **Русский**

## Перезагрузка

`/nahnominimap reload` или `/nm reload` перезагружает конфиг и языковые файлы. Нужно разрешение `nahnominimap.reload`, которое по умолчанию есть у операторов. Игрок видит результат над панелью предметов, консоль — в журнале.

## Обход ограничений

По умолчанию права обхода **не выдаются операторам**. Можно выдать право на конкретный мод или `nahnominimap.bypass.*` для всех поддерживаемых ограничений.

| Разрешение | Мод |
|---|---|
| `nahnominimap.bypass.xaero-minimap` | Xaero's Minimap |
| `nahnominimap.bypass.xaero-worldmap` | Xaero's World Map |
| `nahnominimap.bypass.diorama` | Diorama |
| `nahnominimap.bypass.journeymap` | JourneyMap |
| `nahnominimap.bypass.voxelmap` | VoxelMap |
| `nahnominimap.bypass.conflux-map` | Conflux Map |
| `nahnominimap.bypass.*` | Все перечисленные |

Явный запрет отдельного права имеет приоритет над `*`. Например, команда LuckPerms для одного игрока:

```text
/lp user PlayerName permission set nahnominimap.bypass.xaero-minimap true
```

## Уведомления

Операторы по умолчанию получают отдельные права на уведомления. Право `nahnominimap.alert.*` выдаёт все уведомления; также можно выдавать права по отдельности:

```text
nahnominimap.alert.xaero-minimap
nahnominimap.alert.xaero-worldmap
nahnominimap.alert.journeymap
nahnominimap.alert.voxelmap
nahnominimap.alert.conflux-map
nahnominimap.alert.wmap
nahnominimap.alert.surveyor-framework
```

Явный запрет отдельного права важнее `*`. Уведомления также должны быть включены в конфиге. Право `nahnominimap.alert-exempt` исключает его владельца из уведомлений об обнаружении, но не даёт обход блокировки.
