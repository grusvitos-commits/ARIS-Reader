# ARIS Reader — Development log / Бортжурнал

## 2026-12-27 — Long-form CPU test / Озвучка длинного текста на CPU

### Test configuration / Конфигурация

- Windows 10 Pro 22H2, Intel Core i5-4590 (4 physical cores, 4 logical threads).
- 16 GB DDR3 RAM; NVIDIA GT 1030 with 2 GB VRAM.
- Synthesis was performed on the CPU because the available GPU memory was insufficient to hold the full speech model. / Синтез выполнялся на CPU: видеопамяти GT 1030 недостаточно для размещения всей модели.
- Background profile: one logical CPU and low process priority for the synthesis and acoustic verification stages. / Фоновый профиль: один логический процессор и низкий приоритет синтеза и проверки.
- Pipeline: contextual stress prediction → role-based synthesis → acoustic stress verification → MP3.
- Models: RUAccent Large, Russian stress-aware Qwen3-TTS, Meter2.

### Measured results / Фактические замеры

| Metric / Показатель | Result / Результат |
|---|---:|
| Words / Слова | 1,446 |
| Characters including whitespace / Символы с пробелами и переносами | 9,320 |
| Synthesized segments / Озвученные фрагменты | 133 |
| Audio duration / Длительность аудио | 752.240 s (12:32) |
| MP3 size / Размер MP3 | 9,027,980 bytes |
| Text preparation / Подготовка текста | 15.525 s |
| Synthesis stage wall time / Этап синтеза | 9,767.709 s |
| Verification stage wall time / Этап проверки | 513.757 s |
| Entire job including overhead / Полное время | 10,301.26 s (2:51:41) |
| Average total CPU utilization, synthesis process / Средняя загрузка CPU процессом синтеза | 24.119% |
| Stress checks / Проверенные ударения | 758 |
| Matches with expected markup / Совпадения с разметкой | 756 |
| Mismatch / Несовпадение | 1 |
| Unknown / Не определено | 1 |

One CPU core reached 100% in a screenshot taken during the long run; other cores were lightly loaded. The highest displayed current core temperature was 59°C, with an observed maximum of 60°C at that point. The MP3 decoded successfully from beginning to end.

The entire processing run took about 13.7 times the resulting audio duration. Performance can differ on other hardware, depending on CPU, memory, model settings and workload. The stress check measures agreement with the model's expected markup, not proven linguistic accuracy. The reference source text and audio are not distributed.

Через приблизительно два часа работы одно ядро было загружено на 100%, остальные были слабо загружены. На скриншоте самая высокая текущая температура ядра составляла 59°C, максимальная за наблюдение — 60°C. Полученный MP3 проверен полным декодированием без ошибок.

Полная обработка заняла примерно в 13,7 раза больше времени, чем длилось полученное аудио. На другом железе скорость будет зависеть от процессора, памяти, моделей и нагрузки. Проверка ударений оценивает совпадение с ожидаемой разметкой, а не абсолютную правильность произношения. Исходный текст теста и аудиозапись не распространяются.

### Next experiments / Следующие эксперименты

- Compare longer runs in one-core and normal modes using the same text and settings. / Сравнить продолжительные тесты двух режимов на одинаковом тексте.
- Report wall time, audio duration, CPU and peak memory together. / Фиксировать время, длительность аудио, загрузку CPU и пиковое потребление ОЗУ.
- Expand tests for ambiguous stress and dialogue roles. / Расширить тесты неоднозначных ударений и ролей.
- Verify redistribution licenses and installation on a clean Windows system before publishing an installer. / Проверить лицензии и установку на чистой Windows перед выпуском.


## 2026-12-30 — public beta 0.9.6 / публичная бета

Release candidate: official VoiceDesign CPU synthesis, setup wizard, bilingual UI, direct speaker assignment/new character, audio metadata and exports. Installer and voices tested on the developer PC; independent clean Windows installations remain unverified. Earlier research pipeline experiments are not included in this beta.

Подготовлена первая публичная бета: официальный VoiceDesign, мастер подготовки, два языка, ручное назначение и добавление героя, экспорт и метаданные. Проверена на ПК разработчика, независимая установка на чистой Windows пока не проверена. Ранний исследовательский конвейер не входит в эту сборку.
