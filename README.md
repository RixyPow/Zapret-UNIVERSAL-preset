# Zapret Universal Presets

> [!IMPORTANT]
> **Актуальные версии пресетов (`Universal V14` и `Universal V14 Lite` со встроенным YT FIX и усилением QUIC) выходят и обновляются внутри [NetZapret](https://github.com/RixyPow/netzapret).**
>
> **[⬇ Скачать NetZapret для Windows](https://github.com/RixyPow/netzapret/releases/latest)** · [Вики](https://github.com/RixyPow/netzapret-wiki) · [Телеграм-канал](https://t.me/netzapret23)
>
> Ставить пресеты вручную не нужно: все свежие пресеты, движок Zapret 2 (`winws2`), точечный VPN (`sing-box`), прокси для Telegram без VPN и автообновление уже встроены в NetZapret. В этом репозитории лежат отдельные `.txt`-файлы пресетов (до V13) для тех, кто пользуется Zapret 2 без NetZapret.

Готовые универсальные пресеты для **[NetZapret](https://github.com/RixyPow/netzapret)** и совместимых сборок **Zapret 2**.

---

## 🇷🇺 Русский

### Что здесь находится

Здесь выложены отдельные `.txt`-файлы универсальных пресетов (до `Universal V13`).

Актуальная ветка **`Universal V14` / `Universal V14 Lite`** поддерживается и обновляется напрямую в основном репозитории **[RixyPow/netzapret](https://github.com/RixyPow/netzapret)** (`presets/`).

### Пресеты в этом репозитории

| Файл | Описание |
| --- | --- |
| `Universal V13 YT FIX.txt` | V13 с фиксом зарубежных узлов видео YouTube. |
| `Universal V13 Lite.txt` | Облегчённая версия V13. |
| `Universal V13.txt` | Полная версия V13. |
| `Universal V12.txt` / `V12 Lite.txt` | Предыдущее поколение V12. |
| `Universal V11.txt` / `V11 Lite.txt` | Предыдущее поколение V11. |
| `Universal V5.txt` – `Universal V10.txt` | Архивные версии пресетов. |
| `Universal V2.1.txt` / `V2.1 voice ALT.txt` | Ранние версии (включая альтернативу для голоса Discord). |

### Что покрывают универсальные пресеты

В зависимости от версии пресета правила рассчитаны на:

* YouTube / `googlevideo`
* Discord — текст, медиа и голосовой трафик
* Facebook / Instagram / Twitter (X) / LinkedIn
* ChatGPT / Gemini / Notion / Claude / DeepSeek
* RuTracker / rutor и другие торрент-ресурсы
* Riot / Valorant / League of Legends
* различные домены из списков блокировок
* TCP, TLS, QUIC, UDP и другие необходимые протоколы

Российские сайты и адреса из исключений не должны обрабатываться десинком без необходимости.

---

## NetZapret

Основной проект, в котором развиваются эти пресеты — **[RixyPow/netzapret](https://github.com/RixyPow/netzapret)**:

* готовый графический интерфейс для Windows 10/11 — ничего настраивать вручную не нужно;
* внутри уже есть актуальные пресеты `Universal V14` / `V14 Lite`, движок `winws2`, точечный VPN (`sing-box`), бесплатный WARP, прокси для Telegram без VPN и автообновление;
* **[Скачать последнюю версию](https://github.com/RixyPow/netzapret/releases/latest)**.

### Если нужен отдельный `.txt` из этого репозитория

1. Скачайте нужный `.txt`-пресет из списка файлов выше.
2. Импортируйте его в NetZapret (раздел «Десинк») или подключите в совместимую сборку Zapret 2.
3. Запустите обход и проверьте работу нужных сервисов.

---

## Zapret 2

Пресеты основаны на формате и возможностях **Zapret 2**.

Если вы используете оригинальный Zapret 2 или другую GUI-сборку, совместимость конкретного пресета зависит от используемых в нём параметров, Lua-модулей и списков.

Оригинальный проект: [bol-van/zapret2](https://github.com/bol-van/zapret2)

---

## ⚠️ Если какой-то сервис всё равно не работает

Работа пресета зависит от конкретного провайдера, типа блокировки и текущей конфигурации сети.

Десинк не решает все виды блокировок. Например, проблемы на уровне DNS, блокировки по IP или отказ сайта по стране требуют пина в hosts или VPN (в NetZapret это решается в одном окне без конфликта с десинком).

Если после запуска пресета сервис не работает:

1. Проверьте DNS.
2. Запустите «Проверку блокировок» и «Диагностику» в NetZapret.
3. Попробуйте другой пресет или автоподбор маршрута («Сайт не открывается?»).
4. Проверьте, не мешает ли другой VPN или обход на WinDivert.
5. Убедитесь, что используется актуальная версия NetZapret и пресета `Universal V14`.

---

## Структура правил

Пресеты состоят из отдельных блоков правил `--new`, каждый из которых предназначен для определённых доменов, списков или протоколов.

В зависимости от пресета могут использоваться стратегии:

* `multidisorder` — обработка TCP/TLS-трафика;
* `send` / `syndata` — отдельные сценарии для TCP-трафика;
* `fake` — работа с QUIC/UDP и другими протоколами;
* дополнительные правила для Discord, YouTube и других сервисов.

Конкретный набор правил может меняться между версиями пресета.

---

## Дисклеймер

Пресеты предоставляются **«как есть»** и предназначены для личного и образовательного использования.

Результат работы зависит от провайдера, сети, используемой версии NetZapret/Zapret 2 и текущих методов блокировки.

Пользователь самостоятельно отвечает за соблюдение законодательства своей юрисдикции.

---

## 🇬🇧 English

### About

> **Up-to-date presets (`Universal V14` / `Universal V14 Lite` with built-in YouTube fix and QUIC upgrade) are maintained and auto-updated inside [NetZapret](https://github.com/RixyPow/netzapret).**
> **[Download NetZapret for Windows](https://github.com/RixyPow/netzapret/releases/latest)**

This repository keeps standalone `.txt` preset snapshots (up to `Universal V13`) for Zapret 2.

### Presets

| File | Description |
| --- | --- |
| `Universal V13 YT FIX.txt` | V13 preset with YouTube video node fix. |
| `Universal V13 Lite.txt` | Lightweight V13 preset. |
| `Universal V13.txt` | Full V13 preset. |
| `Universal V5.txt` – `V12.txt` | Previous and archived preset versions. |

### NetZapret & Zapret 2

* Main GUI application with built-in latest presets, split-tunnel VPN (`sing-box`), Telegram proxy and auto-updates: **[RixyPow/netzapret](https://github.com/RixyPow/netzapret)**
* Original Zapret 2 project: **[bol-van/zapret2](https://github.com/bol-van/zapret2)**

### Disclaimer

Presets are provided **“as is”** for personal and educational use. Results depend on ISP, network setup, and current filtering methods. Users are responsible for complying with local laws.
