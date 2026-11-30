# Samsung POWERbot-S for Home Assistant

[![HACS](https://img.shields.io/badge/HACS-Custom-41BDF5.svg?logo=homeassistantcommunitystore&logoColor=white)](https://github.com/hacs/integration)
[![Validate](https://img.shields.io/github/actions/workflow/status/TSOrest/powerbot-s-ha/validate.yml?branch=main&label=Validate&logo=github)](https://github.com/TSOrest/powerbot-s-ha/actions/workflows/validate.yml)
[![GitHub Release](https://img.shields.io/github/v/release/TSOrest/powerbot-s-ha?label=Release&color=blue)](https://github.com/TSOrest/powerbot-s-ha/releases)
[![Built with Claude AI](https://img.shields.io/badge/Built_with-Claude_AI-FF6B35)](https://anthropic.com)

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=TSOrest&repository=powerbot-s-ha&category=integration)

> **[Українська версія нижче](#українська)**

---

## English

Custom Home Assistant integration for the **Samsung VR7700 (POWERbot-S)** robot vacuum, using the **mzrobo.com** cloud that the POWERbot-S mobile app talks to.

### Features

| Entity | Type | Description |
|--------|------|-------------|
| Vacuum | `vacuum` | Start, stop, pause/resume, return to dock, locate (beep), suction (off / quiet / low / normal / turbo / max) |
| Status | `sensor` | Raw state string from the cloud (`cleaning`, `charging_finish`, …) |
| Battery | `sensor` | Battery level (%) |
| Fan speed | `sensor` | Current suction level |
| Connection | `sensor` | online / offline (diagnostic) |
| Problem | `binary_sensor` | `on` when the robot reports an error |
| Cleaning | `binary_sensor` | `on` while cleaning |
| Docked | `binary_sensor` | `on` while in the charging dock |
| Connectivity | `binary_sensor` | `on` when the cloud is reachable (diagnostic) |
| Suction power | `select` | Same as the vacuum's fan speed, for dashboards (off / quiet / low / normal / turbo / max) |
| Water level | `select` | Mop water level (off / low / normal / high) |
| Carpet mode | `switch` | Raise suction on carpets |
| Do not disturb | `switch` | Keep the robot quiet between the start and end times |
| Do not disturb start / end | `time` | Do-not-disturb period |
| Volume | `number` | Voice volume, 0–100 % |
| Voice | `select` | Voice pack (the robot downloads a new one itself) |
| Filter / Side brush / Main brush | `sensor` | Remaining life, % (filter 150 h, side brush 100 h, main brush 200 h) |
| Cleaning mode | `sensor` | Mode of the current or last clean (auto, edge, spot, rooms, zones, …) |
| Cleaned area / Cleaning time | `sensor` | Area (m²) and time (min) of the current or last clean |
| Error | `sensor` | What the robot reports is wrong (dustbin missing, brush tangled, …); `Error code` is a disabled diagnostic sensor with the raw code |
| Map | `image` | The map from the app, with rooms coloured; the `rooms` attribute lists room ids and names |
| Child lock | `switch` | Locks the robot's own buttons |
| Total cleaning time / Total cleaned area / Total cleanings | `sensor` | Totals from the app's cleaning history |
| Last clean | `sensor` | When the last clean started |
| Firmware, Wi-Fi module firmware | `update` | Installed version and whether the cloud offers an update (diagnostic). Install updates from the app |
| Automatic firmware updates | `binary_sensor` | Whether the robot installs firmware updates by itself (diagnostic) |
| Wi-Fi network, IP address, signal strength | `sensor` | The robot's Wi-Fi connection (diagnostic) |
| Since sensor cleaning | `sensor` | Hours since the sensors were last cleaned |
| Room N name | `text` | Renames a room; the app shows the same name, and `clean_rooms` accepts it |
| Schedule N | `switch` | Turns a schedule made in the app on or off; attributes show days, start, duration, mode, suction and water |

#### Extra commands (`vacuum.send_command`)

| Command | Params | What it does |
|---------|--------|--------------|
| `move` | `direction`: forward / back / left / right, `duration`: seconds (default 1, max 5) | Drives the robot by hand for a moment, then stops it |
| `clean_rooms` | `rooms`: list of room names or ids (see the vacuum's `rooms` attribute), `times`: 1–3 | Cleans only those rooms |

```yaml
action: vacuum.send_command
target:
  entity_id: vacuum.powerbot
data:
  command: move
  params:
    direction: forward
    duration: 1
```

### Supported models

| Model | Model code | Support |
|-------|------------|---------|
| POWERbot-S VR7700 (Europe) | 610VR510 | Full, tested |
| POWERbot-S VR7700 (North America) | 620VR520 | State and battery only until control is confirmed on a real robot |
| Any other robot in the POWERbot-S app | — | State and battery only; Home Assistant shows a repair notice with the model details |
| A robot whose model can't be read | — | State and battery only. Setup asks for the model when the cloud doesn't give it (and for the Device ID if the account's robot list is empty) |

The water level control appears only when the robot reports a mop attached.

### Requirements

- Home Assistant **2025.2** or newer (2026.3+ shows the integration icon)
- An account in the **POWERbot-S** Android/iOS app with your robot added to it

### Installation via HACS

1. Click the **Open your Home Assistant instance** button above, or in HACS open **⋮ → Custom repositories** and add `https://github.com/TSOrest/powerbot-s-ha` as type **Integration**
2. Find **Samsung POWERbot-S** and click **Download**
3. Restart Home Assistant

### Manual installation

1. Copy `custom_components/powerbot_s/` to your HA `config/custom_components/` folder
2. Restart Home Assistant

### Setup

1. Go to **Settings → Devices & services → Add integration → Samsung POWERbot-S**
2. Sign in with the email and password from the POWERbot-S app

The robot on your account is added automatically. If the account has several robots, you pick one from a list (add the integration again for each robot). If the stored login ever stops working, Home Assistant asks you to sign in again.

### Dashboard

On the device page Home Assistant only groups entities into Controls, Configuration, Sensors and Diagnostic; an integration cannot add its own groups there. For your own grouping, add a dashboard: Settings → Dashboards → Add dashboard → New dashboard from scratch, then ⋮ → Edit → ⋮ → Raw configuration editor, and paste the YAML below. Replace `powerbot` with your robot's entity id prefix (see the vacuum entity), and add a `switch.…_schedule_N` tile for each schedule.

```yaml
type: sections
title: POWERbot
sections:
  - type: grid
    cards:
      - type: heading
        heading: Control
      - type: tile
        entity: vacuum.powerbot
        features:
          - type: vacuum-commands
            commands: [start_pause, stop, return_home, locate]
        grid_options:
          columns: full
      - type: picture-entity
        entity: image.powerbot_map
        show_state: false
        grid_options:
          columns: full
      - type: tile
        entity: sensor.powerbot_battery
      - type: tile
        entity: sensor.powerbot_error
      - type: tile
        entity: select.powerbot_suction_power
        features:
          - type: select-options
        grid_options:
          columns: full
      - type: tile
        entity: select.powerbot_water_level
        features:
          - type: select-options
        grid_options:
          columns: full
      - type: tile
        entity: switch.powerbot_carpet_mode
        features:
          - type: toggle
  - type: grid
    cards:
      - type: heading
        heading: Schedule
      - type: tile
        entity: switch.powerbot_schedule_1
      - type: tile
        entity: switch.powerbot_do_not_disturb
      - type: tile
        entity: time.powerbot_do_not_disturb_start
      - type: tile
        entity: time.powerbot_do_not_disturb_end
  - type: grid
    cards:
      - type: heading
        heading: Sound
      - type: tile
        entity: number.powerbot_volume
        features:
          - type: numeric-input
            style: slider
        grid_options:
          columns: full
      - type: tile
        entity: select.powerbot_voice
        grid_options:
          columns: full
  - type: grid
    cards:
      - type: heading
        heading: About the device
      - type: tile
        entity: sensor.powerbot_status
      - type: tile
        entity: sensor.powerbot_cleaning_mode
      - type: tile
        entity: sensor.powerbot_cleaned_area
      - type: tile
        entity: sensor.powerbot_cleaning_time
      - type: tile
        entity: sensor.powerbot_filter
      - type: tile
        entity: sensor.powerbot_side_brush
      - type: tile
        entity: sensor.powerbot_main_brush
      - type: tile
        entity: binary_sensor.powerbot_connectivity
```

### Troubleshooting

Enable debug logging and check the HA log:

```yaml
logger:
  default: warning
  logs:
    custom_components.powerbot_s: debug
```

---

## Українська

Інтеграція Home Assistant для робота-пилососа **Samsung VR7700 (POWERbot-S)**. Працює через хмару **mzrobo.com**, яку використовує мобільний додаток POWERbot-S.

### Можливості

| Сутність | Тип | Опис |
|----------|-----|------|
| Пилосос | `vacuum` | Старт, стоп, пауза/продовження, на базу, пошук (звуковий сигнал), потужність всмоктування (вимк. / тихо / низька / нормальна / турбо / максимум) |
| Стан | `sensor` | Рядок стану з хмари (`cleaning`, `charging_finish`, …) |
| Батарея | `sensor` | Рівень заряду (%) |
| Швидкість вентилятора | `sensor` | Поточний рівень всмоктування |
| З'єднання | `sensor` | онлайн / офлайн (діагностика) |
| Проблема | `binary_sensor` | `on`, коли робот повідомляє про помилку |
| Прибирання | `binary_sensor` | `on` під час прибирання |
| На базі | `binary_sensor` | `on`, коли робот на зарядній станції |
| Підключення | `binary_sensor` | `on`, коли хмара доступна (діагностика) |
| Потужність всмоктування | `select` | Те саме, що потужність на пилососі, для панелей (вимк. / тихо / низька / нормальна / турбо / максимум) |
| Подача води | `select` | Подача води для вологого прибирання (вимк. / низький / нормальний / високий) |
| Режим килима | `switch` | Підвищує всмоктування на килимах |
| Не турбувати | `switch` | Робот мовчить між часом початку і кінця |
| Початок / кінець «Не турбувати» | `time` | Період «Не турбувати» |
| Гучність | `number` | Гучність голосу, 0–100 % |
| Голос | `select` | Голосовий пакет (робот сам завантажує новий) |
| Фільтр / Бічна щітка / Основна щітка | `sensor` | Залишок ресурсу, % (фільтр 150 год, бічна щітка 100 год, основна 200 год) |
| Режим прибирання | `sensor` | Режим поточного або останнього прибирання (авто, вздовж стін, точкове, кімнати, зони, …) |
| Прибрана площа / Час прибирання | `sensor` | Площа (м²) і час (хв) поточного або останнього прибирання |
| Помилка | `sensor` | Що робот повідомляє як проблему (немає контейнера, заплутана щітка, …); «Код помилки» — вимкнений діагностичний сенсор із сирим кодом |
| Карта | `image` | Карта із застосунку з розфарбованими кімнатами; атрибут `rooms` містить номери й назви кімнат |
| Блокування від дітей | `switch` | Блокує кнопки на самому роботі |
| Загальний час прибирання / Загальна прибрана площа / Кількість прибирань | `sensor` | Підсумки з історії прибирань у застосунку |
| Останнє прибирання | `sensor` | Коли почалося останнє прибирання |
| Прошивка, Прошивка Wi-Fi модуля | `update` | Встановлена версія і чи пропонує хмара оновлення (діагностика). Оновлення встановлюються із застосунку |
| Автооновлення прошивки | `binary_sensor` | Чи оновлює робот прошивку сам (діагностика) |
| Мережа Wi-Fi, IP-адреса, рівень сигналу | `sensor` | Підключення робота до Wi-Fi (діагностика) |
| Після очищення датчиків | `sensor` | Скільки годин минуло з останнього очищення датчиків |
| Назва кімнати N | `text` | Перейменовує кімнату; застосунок показує ту саму назву, і `clean_rooms` її приймає |
| Розклад N | `switch` | Вмикає або вимикає розклад, створений у застосунку; атрибути показують дні, початок, тривалість, режим, всмоктування і воду |

#### Додаткові команди (`vacuum.send_command`)

| Команда | Параметри | Що робить |
|---------|-----------|-----------|
| `move` | `direction`: forward / back / left / right, `duration`: секунди (типово 1, максимум 5) | Ненадовго рушає робота вручну, потім зупиняє |
| `clean_rooms` | `rooms`: список назв або номерів кімнат (див. атрибут `rooms` пилососа), `times`: 1–3 | Прибирає лише ці кімнати |

### Підтримувані моделі

| Модель | Код моделі | Підтримка |
|--------|------------|-----------|
| POWERbot-S VR7700 (Європа) | 610VR510 | Повна, перевірена |
| POWERbot-S VR7700 (Північна Америка) | 620VR520 | Лише стан і заряд, доки керування не перевірять на справжньому роботі |
| Будь-який інший робот у застосунку POWERbot-S | — | Лише стан і заряд; Home Assistant показує сповіщення з даними моделі |
| Робот, модель якого не вдалося прочитати | — | Лише стан і заряд. Налаштування запитує модель, коли хмара її не повідомляє (і Device ID, якщо список роботів в акаунті порожній) |

Керування рівнем води з'являється, лише коли робот повідомляє, що мопа встановлена.

### Вимоги

- Home Assistant **2025.2** або новіший (іконка інтеграції показується з 2026.3)
- Акаунт у додатку **POWERbot-S** для Android/iOS, до якого додано робота

### Встановлення через HACS

1. Натисніть кнопку **Open your Home Assistant instance** вище, або в HACS відкрийте **⋮ → Користувацькі репозиторії** і додайте `https://github.com/TSOrest/powerbot-s-ha` як тип **Integration**
2. Знайдіть **Samsung POWERbot-S** і натисніть **Завантажити**
3. Перезапустіть Home Assistant

### Ручне встановлення

1. Скопіюйте `custom_components/powerbot_s/` до папки `config/custom_components/` вашого HA
2. Перезапустіть Home Assistant

### Налаштування

1. Відкрийте **Налаштування → Пристрої та служби → Додати інтеграцію → Samsung POWERbot-S**
2. Увійдіть з email і паролем від додатку POWERbot-S

Робот з вашого акаунта додається автоматично. Якщо на акаунті кілька роботів, ви обираєте одного зі списку (для кожного робота інтеграцію додають окремо). Якщо збережений вхід перестане працювати, Home Assistant попросить увійти знову.

### Панель

На сторінці пристрою Home Assistant групує сутності лише на Керування, Налаштування, Сенсори й Діагностику; інтеграція не може додати там власні групи. Для власного групування створіть панель: Налаштування → Панелі → Додати панель → Нова панель з нуля, далі ⋮ → Редагувати → ⋮ → Редактор сирої конфігурації, і вставте YAML нижче. Замініть `powerbot` на префікс сутностей вашого робота (див. сутність пилососа) і додайте плитку `switch.…_schedule_N` для кожного розкладу.

```yaml
type: sections
title: POWERbot
sections:
  - type: grid
    cards:
      - type: heading
        heading: Керування
      - type: tile
        entity: vacuum.powerbot
        features:
          - type: vacuum-commands
            commands: [start_pause, stop, return_home, locate]
        grid_options:
          columns: full
      - type: picture-entity
        entity: image.powerbot_map
        show_state: false
        grid_options:
          columns: full
      - type: tile
        entity: sensor.powerbot_battery
      - type: tile
        entity: sensor.powerbot_error
      - type: tile
        entity: select.powerbot_suction_power
        features:
          - type: select-options
        grid_options:
          columns: full
      - type: tile
        entity: select.powerbot_water_level
        features:
          - type: select-options
        grid_options:
          columns: full
      - type: tile
        entity: switch.powerbot_carpet_mode
        features:
          - type: toggle
  - type: grid
    cards:
      - type: heading
        heading: Розклад
      - type: tile
        entity: switch.powerbot_schedule_1
      - type: tile
        entity: switch.powerbot_do_not_disturb
      - type: tile
        entity: time.powerbot_do_not_disturb_start
      - type: tile
        entity: time.powerbot_do_not_disturb_end
  - type: grid
    cards:
      - type: heading
        heading: Звук
      - type: tile
        entity: number.powerbot_volume
        features:
          - type: numeric-input
            style: slider
        grid_options:
          columns: full
      - type: tile
        entity: select.powerbot_voice
        grid_options:
          columns: full
  - type: grid
    cards:
      - type: heading
        heading: Про пристрій
      - type: tile
        entity: sensor.powerbot_status
      - type: tile
        entity: sensor.powerbot_cleaning_mode
      - type: tile
        entity: sensor.powerbot_cleaned_area
      - type: tile
        entity: sensor.powerbot_cleaning_time
      - type: tile
        entity: sensor.powerbot_filter
      - type: tile
        entity: sensor.powerbot_side_brush
      - type: tile
        entity: sensor.powerbot_main_brush
      - type: tile
        entity: binary_sensor.powerbot_connectivity
```

### Діагностика

Увімкніть налагоджувальне логування і перегляньте журнал HA:

```yaml
logger:
  default: warning
  logs:
    custom_components.powerbot_s: debug
```

---

## License

MIT License — see [LICENSE](LICENSE)
