# Ресурспаки

[English](Resource-Packs) | **Русский**

Интеграция позволяет оформить сообщения об ограничениях в поддерживаемых интерфейсах и восстановить название тестового блока, используемого для ограничения Xaero. Самим блокировкам и уведомлениям плагин ресурспаков не обязателен; для оформления игрок должен принять ресурспак.

```yaml
resource-pack:
  enabled: true
  provider: none
  rebuild-on-reload: false
```

`enabled: false` отключает интеграцию, но не удаляет автоматически файлы, уже созданные в паке. `provider: none` и `auto` выбирают установленный провайдер автоматически; чтобы выбрать вручную, укажи `itemsadder`, `nexo`, `craftengine` или `oraxen`. При нескольких установленных провайдерах автоматический выбор следует этому порядку.

| Провайдер | Папка assets относительно папки сервера |
|---|---|
| ItemsAdder | `plugins/ItemsAdder/contents/dev/resourcepack/assets` |
| Nexo | `plugins/Nexo/pack/external_packs/NahNoMinimap/assets` |
| CraftEngine | `plugins/CraftEngine/resources/nahnominimap/resourcepack/assets` |
| Oraxen | `plugins/Oraxen/pack/assets` |

Языковые JSON объединяются: посторонние ключи сохраняются, ключи NahNoMinimap обновляются. Проверь конфликты, если другие паки меняют те же ключи. Провайдеры могут по-разному объединять и выдавать файлы; проверь итоговый пак на сервере. Для CraftEngine убедись, что языковые JSON объединяются с другими ресурсами.

## Пересборка

После изменения текста или файлов пересобери и выдай пак через своего провайдера:

| Провайдер | Команда |
|---|---|
| ItemsAdder | `/iazip` |
| Nexo | `/nexo reload pack` |
| CraftEngine | `/craftengine reload all` |
| Oraxen | `/oraxen reload pack` |

При `rebuild-on-reload: true` плагин может запросить пересборку после `/nm reload`. При `false` пересобирай вручную. Убедись, что игроки получили и приняли новый пак. Если провайдер не установлен, изменения ресурспака нужно подготовить вручную.
