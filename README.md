<p align="center">
  <img src="assets/logo.png" alt="QP Visual" width="128" />
</p>

<h1 align="center">QP Visual</h1>

<p align="center">
  Легитный визуальный Minecraft-клиент и современный десктопный лаунчер под <strong>Fabric 1.21.1–1.21.11</strong> (Java 21).
</p>

---

## Возможности

### Лаунчер
- **Поддержка Fabric 1.21.1–1.21.11** с переключением версий и опцией **ViaFabricPlus** для подключения к серверам прошлых версий (1.16.5–1.21.x).
- **Интеграция с Modrinth:** поиск с сортировкой и пагинацией, профили сборок, автоустановка зависимостей и кнопка быстрой оптимизации.
- **Моды, шейдеры и ресурспаки:** установка и проверка обновлений прямо из лаунчера с численным подбором совместимых версий.
- **Автообновление и откат версий:** встроенная проверка релизов на GitHub, потоковая загрузка с проверкой **SHA-256**, тихое обновление для `Setup`, самозамена для `Portable` и откат на прошлые версии в 1 клик.
- **Быстрый вход на серверы** (`--quickPlayMultiplayer`) и добавление собственных IP.
- **Аккаунты и конфиги:** офлайн-профили и Microsoft (Device Code OAuth), импорт/экспорт/дублирование JSON-конфигов, выбор Java 21 и ОЗУ.
- **Защита от повторного запуска** — всегда одно окно приложения.

### Визуальный клиент (строго легитный)
Только клиентский рендер, HUD и безопасные QOL-утилиты — без вмешательства в пакеты боя.
- **Интерфейс:** кастомное главное меню, **ClickGUI** (`Right Shift`), Drag & Drop редактор HUD в стиле жидкого стекла с автоподстройкой под разрешение экрана.
- **HUD-виджеты:** Watermark, ArmorHUD, TargetHUD, Keystrokes (с CPS), PotionHUD, Coords & Stats, Music Widget, ArrayList.
- **Визуальные модули:** JumpCircles, Trails, HitMarker, HitParticles, TargetESP, NameTags, Animations, ViewModel, China Hat, Crosshair, Aspect Ratio, Fullbright, NoRender, FreeLook, Zoom, Custom Sky & World Time, Item Physics, Pearl Trajectory.
- **Утилиты и метки:** AutoSprint, BetterChat, FPS Booster, Screenshot Manager, Waypoints, Friends, Configs.

> **Примечание:** клиентский мод `qp-visual-mod-1.0.0.jar` собран под **Fabric 1.21.11** (Java 21). На остальных версиях ветки `1.21.x` лаунчер запускает чистый профиль Fabric с выбранными модами из Modrinth.

---

## Что скачать

Перейдите в раздел **[Releases](https://github.com/qpwqp069-sys/QP-Visual/releases/latest)** и выберите нужный файл:

| Файл | Назначение |
| --- | --- |
| **`QP-Visual-Setup-<ver>.exe`** | Установщик для Windows (NSIS). Рекомендуемый вариант — поддерживает тихое автообновление. |
| **`QP-Visual-Portable-<ver>.exe`** | Портативная версия без установки. Обновляется заменой файла рядом с собой. |
| **`qp-visual-mod-<ver>.jar`** | Отдельный мод QP Visual для Fabric `1.21.11` (если запускаете через свой лаунчер). |

### Требования
- **Windows 10 / 11 (x64)**
- **Java 21** (например, Eclipse Temurin 21)

---

## Баг-репорты и предложения

Нашли ошибку или хотите предложить идею? Создайте задачу в разделе **[Issues](https://github.com/qpwqp069-sys/QP-Visual/issues)** и укажите:
1. Версию лаунчера и Minecraft.
2. Режим запуска (`Setup` или `Portable`).
3. Шаги для воспроизведения и текст ошибки / лог запуска.

---

<sub>Copyright © 2026 QP Visual. All Rights Reserved.</sub>