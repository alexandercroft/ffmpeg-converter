# FFMPEG // Converter

[English](README.md) · **Русский**

<p align="center"><img src="assets/preview.png" alt="Интерфейс FFMPEG Converter" width="860"></p>

Локальный конвертер: перетащи видео или аудио в окно браузера и получи **MOV** (ProRes, H.264, H.265), **MP3** или **WAV**. Работает на твоём компьютере, файлы никуда не отправляются. Построен на [FFmpeg](https://ffmpeg.org/), пакеты Python ставить не нужно.

## Быстрый старт

```bash
git clone https://github.com/alexandercroft/ffmpeg-converter.git
cd ffmpeg-converter
./run.sh
```

`run.sh` проверит зависимости, поставит недостающий FFmpeg и откроет браузер. На Windows запусти **`run.bat`**. Нет Python 3 — скрипт покажет команду установки.

```bash
./run.sh --check     # только проверить
./run.sh --install   # только поставить недостающее
```

## Форматы

| Формат | Файл | Для чего |
|---|---|---|
| **ProRes 422 HQ** | `.mov` | монтаж в DaVinci Resolve, Premiere Pro, Final Cut Pro |
| **H.264** | `.mov` | отправка и хранение |
| **H.265 / HEVC** | `.mov` | файл меньше |
| **MP3** | `.mp3` | звук из видео |
| **WAV** | `.wav` | звук без потерь |

На входе — всё, что читает FFmpeg: MP4, MKV, AVI, MOV, WebM и другое. Результат лежит в папке `./out/`.

На Mac H.264 и H.265 кодирует видеоблок Apple, это быстро. На Windows и Linux работают программные кодеки.

## Если не работает

- **FFmpeg не найден после установки** — открой терминал заново и повтори `./run.sh`.
- **Порт 8000 занят** — `PORT=8080 ./run.sh`.
- **macOS не даёт открыть скачанный FFmpeg** — `xattr -dr com.apple.quarantine ./bin`.

Ставишь через нейросеть — дай ей [AGENTS.md](AGENTS.md).

## Другие инструменты автора

- [WASH](https://github.com/alexandercroft/wash/blob/main/README.ru.md) — убирает координаты, метаданные и C2PA из фото и видео на твоём Mac
- [Свой Telegram-бот](https://github.com/alexandercroft/telegram-media-bot/blob/main/README.ru.md) — присылаешь ссылку, получаешь файл или текст
- [The TET](https://github.com/alexandercroft/the-tet/blob/main/README.ru.md) — скачивает медиа из YouTube, Instagram, TikTok, Threads и Telegram
- [SCRIBE](https://github.com/alexandercroft/scribe/blob/main/README.ru.md) — переводит аудио и видео в текст прямо на Mac
- [SCOUT](https://github.com/alexandercroft/scout/blob/main/README.ru.md) — собирает публичный контент конкурента и делает досье
- [Монтаж видео с нейросетью](https://github.com/alexandercroft/ai-video-editing/blob/main/README.ru.md) — как монтировать видео с Claude Code или Codex

## Автор

**Александр Крофт (Alexander Croft)** — блогер и преподаватель: Reels, личный бренд и нейросети для контента.

[alexandercroft.com](https://alexandercroft.com) · [YouTube](https://www.youtube.com/channel/UCBrvDDFaPYonf-a8apTNDpA) · [Telegram](https://t.me/alexandercroft1) · [Instagram](https://instagram.com/alexandercroft)

## Лицензия

[MIT](LICENSE)
