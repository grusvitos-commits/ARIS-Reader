# ARIS Reader

**Local book and text narration for Windows | Локальная озвучка книг и текстов для Windows**

[English](#english) · [Русский](#русский) · [Development log / Бортжурнал](DEVLOG.md) · [Boosty](https://boosty.to/arisproject/posts/2f0e86a5-9eb5-4bed-b3c6-df5ddb7667a3)

> **Development preview / В разработке.** This repository currently documents the project and its experiments. The installer, source code and model weights have not been released yet.  
> Пока здесь описание и результаты экспериментов. Установщик, исходный код и веса моделей ещё не опубликованы.

## English

### Why I started

Most of my projects begin with an everyday problem. I wanted to turn books and text into audio, listen at a comfortable pace and avoid relying on an internet connection. Some narration services seemed too expensive; others disappointed me with misplaced word stress, unnatural pauses or the same voice for every character.

So I decided to build a tool for my own use: **ARIS Reader**.

### What the prototype can do

- Produce speech locally from Russian text, after the necessary models are installed.
- Predict word stress in context before synthesis.
- Assign different reference voices to narrator and dialogue segments; review roles manually.
- Check generated audio against the expected stress markings.
- Play audio at speeds from 1× to 2×.
- Run in a low-priority, single-CPU-core background mode or a normal mode.
- Export narrated audio.

The pipeline combines RUAccent Large for stress prediction, a Russian stress-aware Qwen3-TTS model for synthesis, and Meter2 for acoustic checks. The checks measure agreement with expected stress markings; they do not prove that every word is linguistically correct.

### Real test on modest hardware

| Metric | Measured result |
|---|---:|
| Processor | Intel Core i5-4590 (4 cores / 4 threads) |
| RAM | 16 GB |
| Graphics card | NVIDIA GT 1030, 2 GB (CPU used for synthesis) |
| Text | 1,446 words, 9,320 characters |
| Output | 12:32 of MP3 audio |
| Background profile | One CPU core |
| Overall processing time | 2 h 51 min 41 s |
| Average CPU load during synthesis | 24.1% of total CPU capacity |

The computer remained usable during the test. These are measurements from a particular run, not performance promises. See the [development log](DEVLOG.md) for the full breakdown.

### What comes next

Finish the Windows interface, improve ambiguous-word handling and role recognition, test chapter navigation and recovery, then prepare a clean-PC installer with a verified model-download workflow. A public release depends on testing and reviewing component/model redistribution rights.

Feedback and suggestions are welcome in [Issues](https://github.com/grusvitos-commits/ARIS-Reader/issues) and on [Boosty](https://boosty.to/arisproject). The separate Android notebook project lives at [ARIS Notebook](https://github.com/grusvitos-commits/ARIS-Updates).

## Русский

### Как появилась идея

Все мои проекты начинаются примерно одинаково: сталкиваюсь с какой-то проблемой и думаю, а что, если попробовать решить её самому? Хотелось превращать книги и тексты в аудио, слушать их в удобном темпе и не зависеть от интернета. Одни сервисы казались слишком дорогими, другие не устраивали качеством: неправильные ударения, неестественные паузы и один голос на всех персонажей.

Так появилась идея **ARIS Reader**, локальной читалки для Windows.

### Что уже умеет прототип

- Озвучивать русские тексты локально после установки необходимых моделей.
- Расставлять ударения с учётом контекста.
- Назначать разные голоса рассказчику и персонажам, проверять роли вручную.
- Проверять получившуюся речь на соответствие ожидаемым ударениям.
- Воспроизводить аудио со скоростью от 1× до 2×.
- Работать в фоновом режиме на одном ядре с низким приоритетом или в обычном режиме.
- Сохранять аудиофайл.

RUAccent Large подготавливает ударения, русскоязычный вариант Qwen3-TTS озвучивает текст, Meter2 оценивает соответствие ударений в аудио заданной разметке. Совпадение с разметкой не означает, что все ударения безошибочны.

### Реальный тест на доступном железе

| Показатель | Результат |
|---|---:|
| Процессор | Intel Core i5-4590, 4 ядра / 4 потока |
| ОЗУ | 16 ГБ |
| Видеокарта | NVIDIA GT 1030, 2 ГБ (синтез на CPU) |
| Текст | 1 446 слов, 9 320 символов |
| Аудио | 12:32, MP3 |
| Фоновый режим | Одно ядро |
| Полное время | 2 ч 51 мин 41 с |
| Средняя загрузка CPU при синтезе | 24,1% от общей мощности процессора |

Компьютером во время эксперимента можно было продолжать пользоваться. Это реальные замеры одного запуска, а не обещание скорости. Подробности в [бортжурнале](DEVLOG.md).

### Дальнейшие планы

Доработка интерфейса, неоднозначных ударений и определения ролей, тестирование разбивки книг по главам и возобновления обработки. Затем подготовка установщика для чистого Windows-ПК с загрузкой и проверкой моделей. Публичный выпуск после тестирования и проверки лицензий компонентов и весов моделей.

Ваши отзывы и идеи приветствуются в [Issues](https://github.com/grusvitos-commits/ARIS-Reader/issues) и на [Boosty](https://boosty.to/arisproject). Блокнот Android развивается отдельно: [ARIS Notebook](https://github.com/grusvitos-commits/ARIS-Updates).
