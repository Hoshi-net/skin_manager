# Где найти моды для Dota 2

> ⚠️ **Важно:** Все файлы моделей, текстур и VPK-контента Dota 2 являются собственностью Valve Corporation. Вы можете использовать их только для личного некоммерческого использования. Не распространяйте извлечённые файлы.

## Площадки

| Сайт | Описание | URL |
|------|----------|-----|
| **GameBanana — Dota 2 Hub** | Крупнейшая площадка для кастомных модов, скинов и эффектов | https://gamebanana.com/games/4874 |
| **Reddit r/DotA2** | Обсуждения модов, гайды по установке | https://www.reddit.com/r/DotA2/search/?q=mods&restrict_sr=1 |
| **Dota 2 Workshop Tools** | Официальные инструменты Valve для создания кастомных игр и контента | https://developer.valvesoftware.com/wiki/Dota_2_Workshop_Tools |

## Как использовать с Skin Manager

1. Найдите мод на GameBanana (обычно в формате ZIP или 7z).
2. Скопируйте **прямую ссылку на скачивание** ZIP-файла.
3. В Skin Manager выберите `[6] Download mod from URL`.
4. Укажите URL и имя мода — программа скачает и распакует автоматически.

## Структура ZIP с GameBanana

Часто авторы модов упаковывают файлы сразу с правильной структурой путей:
```
my_mod.zip
└── models/
    └── heroes/
        └── axe/
            └── axe.vmdl_c
```

Если внутри ZIP есть лишние папки (например, `my_mod/models/...`), распакуйте вручную через `[5] Import mod from ZIP`, а затем переложите файлы в правильную структуру в папке `mods/`.

## Создание своих модов

- Извлекайте оригиналы через **ValveResourceFormat** (VRF): https://github.com/SteamDatabase/ValveResourceFormat
- Редактируйте модели/текстуры в Blender, Photoshop и т.д.
- Конвертируйте обратно через VRF или Workshop Tools.
