# Доп-панель OBS для анонса о стримах в Telegram / Additional OBS panel for announcing streams in Telegram

**На территориях с заблокированным или ограниченным Telegram рекомендуется включать VPN для корректной работы дополнительной панели.** 

**In regions where Telegram is blocked or restricted, it is recommended to use a VPN to ensure the additional panel functions correctly.**

# 📡 Доп-панель OBS для анонса о стримах в Telegram

![OBS Studio](https://img.shields.io/badge/OBS%20Studio-WebSocket%20v5-302E31?style=for-the-badge&logo=obsstudio&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![HTML5](https://img.shields.io/badge/Single%20File-HTML%20%2F%20JS-E34F26?style=for-the-badge&logo=html5&logoColor=white)

Лёгкая и автономная пользовательская док-панель для **OBS Studio**, которая автоматически публикует красивые анонсы о начале и завершении трансляции в ваш Telegram-канал. Работает в виде одного HTML-файла — без серверов, Python и сторонних скриптов.

---

## ✨ Возможности

* **Автоматизация через OBS WebSocket v5** — панель сама отслеживает старт и остановку эфира (поддерживается подключение с паролем и без).
* **Генератор баннеров на лету** — встроенный редактор на базе Canvas создаёт обложки для старта (`● LIVE`) и финала (`■ END`) с вашим фоном, настройкой размытия, затемнения и цвета акцента.
* **Автоопределение игры с Twitch** — автоматически подтягивает текущую категорию со стрима Twitch с возможностью резервного ручного ввода.
* **Умное завершение эфира** — по окончании трансляции панель может автоматически удалить стартовый анонс и опубликовать итоговый пост с длительностью стрима (`{duration}`), игрой (`{game}`) и ссылкой на YouTube для записей.
* **Кнопки площадок** — добавляет под пост inline-кнопки со ссылками на Twitch, YouTube и любую дополнительную платформу (VK Play, Kick и др.).
* **Защита от дублей** — настраиваемый кулдаун защищает канал от повторных постов при случайных переподключениях.
* **Тестирование и лог** — встроенная проверка токена бота/канала, кнопки тестовой отправки и журнал событий прямо в панели.
* **Локальное сохранение** — все настройки и загруженный фон сохраняются в `localStorage` браузера OBS.

---

## 🚀 Установка и подключение

1. Скачайте файл `tg_announce_dock-O.html` в любую удобную папку на ПК.
2. В **OBS Studio** включите WebSocket-сервер:
   * `Инструменты` → `Настройки сервера WebSocket` → поставьте галочку **Включить сервер WebSocket** (порт по умолчанию `4455`).
3. Добавьте панель в интерфейс OBS:
   * `Док-панели` → `Пользовательские док-панели браузера...`
   * **Название док-панели:** `TG Анонсы` (или любое другое)
   * **URL:** полный путь к файлу, например:
     `file:///C:/OBS/tg_announce_dock-O.html`
   * Нажмите **Применить** и закрепите панель в удобном месте окна OBS.

---

## ⚙️ Первичная настройка

1. Создайте бота через [@BotFather](https://t.me/BotFather) и скопируйте его **Token**.
2. Добавьте бота в администраторы вашего Telegram-канала (с правами на публикацию и удаление сообщений).
3. В панели перейдите на вкладку **«Доступы»**:
   * Вставьте токен бота и `@username` (или ID вида `-100...`) вашего канала.
   * Нажмите **«Проверить бота и канал»**.
   * При необходимости укажите порт и пароль от OBS WebSocket и нажмите **«Переподключить OBS»**.
4. Настройте ссылки на вкладке **«Площадки»**, загрузите фон во вкладке **«Дизайн»** и отредактируйте шаблоны текстов во вкладке **«Эфир»**.

### Поддерживаемые теги в тексте постов
* `{game}` — подставляет название игры **жирным шрифтом**.
* `{duration}` — подставляет длительность завершённого стрима (для финального поста).

---

## 🔒 Безопасность

Все данные (токен Telegram-бота, пароль OBS WebSocket, настройки) хранятся **исключительно локально** на вашем компьютере и никуда не передаются, кроме официальных API Telegram и Twitch.


# 📡 Additional OBS panel for announcing streams in Telegram

![OBS Studio](https://img.shields.io/badge/OBS%20Studio-WebSocket%20v5-302E31?style=for-the-badge&logo=obsstudio&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![HTML5](https://img.shields.io/badge/Single%20File-HTML%20%2F%20JS-E34F26?style=for-the-badge&logo=html5&logoColor=white)

A lightweight, standalone Custom Browser Dock for **OBS Studio** that automatically publishes stream start and end announcements to your Telegram channel. Runs as a single HTML file — no backend servers, Python, or external scripts required.

---

## ✨ Features

* **OBS WebSocket v5 Automation** — automatically detects when your stream starts and stops (supports both password-protected and open connections).
* **Built-in Banner Generator** — generates custom `● LIVE` and `■ END` banners on the fly using HTML5 Canvas with custom background images, adjustable blur, darkening, and accent colors.
* **Automatic Twitch Category Sync** — fetches the current game/category directly from Twitch with manual fallback options.
* **Smart Stream End Handling** — optionally deletes the initial live announcement when the stream ends and posts a summary with stream duration (`{duration}`), game (`{game}`), and a YouTube link for VODs.
* **Platform Inline Buttons** — attaches clickable buttons for Twitch, YouTube, and any custom streaming platform (Kick, VK Play, etc.).
* **Anti-Spam Cooldown** — configurable cooldown timer prevents duplicate announcements during accidental reconnects.
* **Built-in Testing & Logs** — verify your Telegram bot and channel connection, send test start/end posts, and monitor activity logs directly inside the dock.
* **Local Persistence** — all settings and uploaded background art are saved locally in OBS browser `localStorage`.

---

## 🚀 Installation

1. Download `tg_announce_dock-O.html` to any folder on your PC.
2. Enable the WebSocket Server in **OBS Studio**:
   * Go to `Tools` → `WebSocket Server Settings` → check **Enable WebSocket server** (default port: `4455`).
3. Add the panel as a Custom Browser Dock:
   * Go to `Docks` → `Custom Browser Docks...`
   * **Dock Name:** `TG Announcements` (or any name you prefer)
   * **URL:** full local path to the file, e.g.:
     `file:///C:/OBS/tg_announce_dock-O.html`
   * Click **Apply** and dock the panel anywhere in your OBS layout.

---

## ⚙️ Configuration

1. Create a bot via [@BotFather](https://t.me/BotFather) and copy its **Bot Token**.
2. Add the bot as an administrator to your Telegram channel (with permissions to post and delete messages).
3. Open the **Access (Доступы)** tab in the panel:
   * Enter your Bot Token and channel `@username` (or numeric ID starting with `-100...`).
   * Click **Check Bot & Channel** to verify the connection.
   * Enter your OBS WebSocket port and password (if enabled) and click **Reconnect OBS**.
4. Configure your links in the **Platforms** tab, customize your banner in the **Design** tab, and edit your post templates in the **Stream** tab.

### Supported Template Tags
* `{game}` — inserts the current game/category in **bold**.
* `{duration}` — inserts the total stream duration (for the stream end post).

---

## 🔒 Privacy & Security

All credentials (Telegram Bot Token, OBS WebSocket password, and preferences) are stored **strictly locally** on your machine and are only sent directly to the official Telegram and Twitch APIs.
