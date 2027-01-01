# ARIS Reader · 0.9.6 Beta

**[Официальный сайт / Official website](https://aris-project.grusvitos.chatgpt.site)**

**Local audiobook studio for Windows | Локальная студия аудиокниг для Windows**

[English](#english) · [Русский](#русский) · [User guide (EN)](docs/GUIDE_EN.md) · [Инструкция (RU)](docs/GUIDE_RU.md) · [Development log / Бортжурнал](DEVLOG.md) · [Boosty](https://boosty.to/arisproject)

> **First public beta / Первая публичная бета.** Tested on one developer PC, not on independent computers yet. Full automatic setup on a machine without Python, FFmpeg or downloaded model files is not independently verified. Please report successes and issues.
>
> Проверено на одном ПК разработчика, на других компьютерах пока нет. Автоматическая установка на действительно чистой Windows без Python, FFmpeg и модели ещё не прошла независимую проверку. Просим сообщать об успешных запусках и проблемах.

## English

ARIS Reader grew from a simple wish: listen to books locally, with different voices for the narrator and characters, at a comfortable pace, without a recurring subscription or advertisements.

### What the beta can do
- Open Russian TXT and FB2 files, split into chapters and identify obvious dialogue tags.
- Manually assign characters; review uncertain lines, create new characters and preview voices.
- Use the official Qwen3-TTS VoiceDesign model locally, on CPU, with one or several cores.
- Narrate chapters or a whole book, pause and resume, show progress and time estimates.
- Play previously generated audio and export MP3/WAV, by chapter or as a complete book, at 0.75×, 1×, 1.25× or 1.5×.
- Keep a local library and resume listening from the saved place.
- Switch the interface between Russian and English. Russian narration is the tested language; the beta is not a promise of full multilingual narration.

### Tested system
Windows 10 x64, Intel Core i5-4590 (4 cores, AVX2), 16 GB RAM. CPU narration needs no discrete GPU. We recommend 20 GB of free storage; the voice model is approximately 4.52 GB and the measured installed runtime is about 1.32 GiB. Windows 11 x64 is expected to work but has not yet been verified. Android, iPadOS and Windows ARM are not supported. Less RAM and other CPUs have not been independently tested.

### Getting started
Download the official setup (about 34.5 MB) from [Releases](https://github.com/grusvitos-commits/ARIS-Reader/releases). Install to your chosen folder. Click Models → Prepare automatically. This downloads missing components from their official sources. The application can run offline after setup. Initial downloads require internet. [Illustrated guide](docs/GUIDE_EN.md).

![Setup wizard](docs/screenshots/en-setup.png)

### Beta limitations
The supported default voice model is the official Qwen3-TTS-12Hz-1.7B-VoiceDesign (Apache-2.0). External local VoiceDesign models must have the compatible architecture and are not guaranteed. Other architectures need adaptation. The local role-analysis Qwen2.5/llama.cpp profile is optional and is not downloaded by the default wizard. Manual role review works without it. Experimental automatic word-stress prediction, stress-aware fine-tunes and Meter2 acoustic checks seen in earlier research logs are not included in this public beta. Synthesis is computationally intensive; measured speed varies by CPU, text and configuration.

### Feedback
If you installed ARIS Reader and it works, please tell us! A short “works on my PC” is valuable. If you have an issue, describe the Windows version, CPU, RAM, stage, and error (do not include private book text or personal paths). [GitHub Issues](https://github.com/grusvitos-commits/ARIS-Reader/issues) · [Boosty](https://boosty.to/arisproject).

## Русский

ARIS Reader начался с простой идеи: слушать книги локально, разными голосами для рассказчика и персонажей, в удобном темпе, без подписки и рекламы.

### Возможности бета-версии
- Открытие TXT/FB2, разбивка на главы и первичное определение очевидных диалогов.
- Ручное назначение героев, проверка спорных реплик, добавление персонажей и предпрослушивание голосов.
- Локальная озвучка официальной Qwen3-TTS VoiceDesign на процессоре, с выбором количества используемых ядер.
- Озвучка отдельных глав, очереди или всей книги, пауза и продолжение, прогресс и оценка времени.
- Встроенный плеер и экспорт MP3/WAV по главам или одним файлом, скорости 0,75×, 1×, 1,25× и 1,5×.
- Личная локальная библиотека и сохранение места прослушивания.
- Интерфейс на русском и английском. Озвучка проверена на русском; полная многоязычность пока не обещается.

### Проверенная конфигурация
Windows 10 x64, Intel Core i5-4590 (4 ядра, AVX2), 16 ГБ ОЗУ. Для синтеза на CPU дискретная видеокарта не нужна. Рекомендуем 20 ГБ свободного места: голосовая модель занимает около 4,52 ГБ, установленная среда около 1,32 ГиБ. Windows 11 x64 ожидается совместимой, но отдельно не проверена. Android, iPadOS и Windows ARM не поддерживаются. Меньший объём оперативной памяти и другие процессоры пока независимо не тестировались.

### Первый запуск
Скачайте установщик (около 34,5 МБ) из [Releases](https://github.com/grusvitos-commits/ARIS-Reader/releases). Установите в выбранную папку. Нажмите «Модели» → «Начать подготовку». Недостающие компоненты загружаются из официальных источников. После подготовки можно работать офлайн. Для первой загрузки нужен интернет. [Иллюстрированная инструкция](docs/GUIDE_RU.md).

![Мастер подготовки](docs/screenshots/ru-setup.png)

### Ограничения бета-версии
Поддерживается официальная Qwen3-TTS-12Hz-1.7B-VoiceDesign (Apache-2.0). Свои VoiceDesign-модели должны иметь совместимую архитектуру, их работоспособность не гарантируется. Для других архитектур потребуется адаптация. Локальный Qwen2.5/llama.cpp для анализа ролей необязателен и по умолчанию не скачивается; вручную проверить роли можно без него. Экспериментальная автоматическая расстановка ударений, дообученные модели и акустическая проверка Meter2 из раннего бортжурнала пока не включены в публичную бета-версию. Синтез нагрузочный, скорость зависит от компьютера, текста и настроек.

### Обратная связь
Если у вас всё получилось и вы начали пользоваться приложением, пожалуйста, напишите об этом! Даже короткое «всё работает» очень поможет развитию проекта. Если не получилось, укажите версию Windows, процессор, ОЗУ, на каком этапе проблема и текст ошибки (без личных данных и текста частной книги). [GitHub Issues](https://github.com/grusvitos-commits/ARIS-Reader/issues) · [Boosty](https://boosty.to/arisproject).

## Credits / Авторство

© 2026 ARIS Project — grusvitos-commits. Created with the assistance of Aris (ChatGPT). / Создано при участии Ариса (ChatGPT).

[Usage terms / Условия использования](LICENSE.md) · [Third-party notices / Сторонние компоненты](THIRD_PARTY_NOTICES.md)
